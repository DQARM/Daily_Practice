# 今日技術練習｜2026/12/04

**主題：Linux / Security × POSIX ACL × 檔案生命週期與權限驗證**  
**難度：★★★★☆｜預估 10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境｜目錄權限沒有改變，為什麼報告更新後維運人員突然無法存取？

你負責驗證 Linux 設備管理平台的報告匯出功能。服務帳號 `collector` 產生報告，維運群組 `ops` 負責修訂，稽核帳號 `reviewer` 只能讀取。新版本新增兩種報告更新方式：直接建立新檔，以及先在暫存目錄產生檔案，再以重新命名方式取代正式檔案。RD 認為只要正式目錄的 ACL 配置沒有變更，所有報告就會遵守相同權限政策。

本題為原創隔離 LAB，帳號、路徑、紀錄與驗收要求均為虛構。

### 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| POSIX ACL | Portable Operating System Interface Access Control List；存取控制清單，用於設定個別帳號及群組的檔案權限。 |
| Access ACL / Default ACL | 存取 ACL／預設 ACL，分別描述物件的存取權限及目錄中建立新物件時使用的初始權限規則。 |
| ACL Mask / `#effective` | ACL 遮罩／有效權限註記，用於表示具名使用者與群組類別權限的上限及實際有效權限。 |
| `getfacl` / `id` | 分別顯示檔案 ACL 與帳號的使用者、群組身分。 |
| `mode` / `umask` | 建立模式／檔案建立遮罩，用於描述檔案建立時的權限參數。 |
| inode / `rename()` | 檔案系統索引節點／重新命名系統呼叫，用於識別檔案物件及操作其路徑名稱。 |
| EACCES | Permission denied；權限遭拒的錯誤代碼，用於觀察存取操作的結果。 |
| Negative Control | 負向對照，以已知不合格的條件檢查測試機制。 |

## 一、已核准需求

正式報告路徑為 `/srv/lab/reports/current.txt`，使用支援 POSIX ACL 的本機 ext4 檔案系統。`collector` 為檔案擁有者；`maint` 屬於 `ops` 群組；`reviewer` 與 `guest` 均不屬於 `ops`，也不是檔案擁有者。所有測試帳號均無可繞過一般檔案權限的特殊能力，且可搜尋正式路徑的各層目錄；只有 `collector` 可新增、刪除或重新命名正式目錄中的檔案。沒有額外安全政策、唯讀掛載或其他寫入者干擾測試。

| ID | Requirement |
|---|---|
| REQ-01 | 每次報告發布成功後，`maint` 必須能讀取及修改報告內容。 |
| REQ-02 | `reviewer` 必須能讀取，但不得修改報告內容；`guest` 不得讀取或修改。 |
| REQ-03 | 直接建立及暫存檔取代兩種更新方式均須滿足 REQ-01、REQ-02，且發布後的報告內容須與該次輸出一致。 |
| REQ-04 | 發布前須保存兩種更新方式的實際帳號存取結果、檔案 ACL、建立與取代操作紀錄，以及版本與檔案內容核對證據。 |

## 二、觀測紀錄

同一版本依序執行三個案例；每個案例均先還原初始環境。下列是正式目錄的 Default ACL，三次測試前後均相同。服務的 `umask` 為 `0027`。

```text
$ getfacl /srv/lab/reports
# 省略目錄本身的 Access ACL
default:user::rwx
default:user:reviewer:r--
default:group::---
default:group:ops:rw-
default:mask::rw-
default:other::---
```

每次測試完成報告發布後，獨立工具用各帳號的新程序直接讀取檔案及嘗試開啟檔案進行寫入，沒有沿用舊檔案描述符。寫入探測不變更內容；三次報告內容均已獨立核對正確。

| 案例 | 產生方式 | maint 讀／寫 | reviewer 讀／寫 | guest 讀／寫 |
|---|---|---|---|---|
| T1 | 正式目錄直接建立，mode=0660 | OK／OK | OK／EACCES | EACCES／EACCES |
| T2 | 正式目錄直接建立，mode=0640 | OK／EACCES | OK／EACCES | EACCES／EACCES |
| T3 | 暫存目錄建立後取代正式檔案 | EACCES／EACCES | EACCES／EACCES | EACCES／EACCES |

各案例發布後的 `getfacl` 節錄如下。三個檔案的擁有者與擁有群組均為 `collector`。

```text
T1:
user::rw-
user:reviewer:r--
group::---
group:ops:rw-
mask::rw-
other::---

T2:
user::rw-
user:reviewer:r--
group::---
group:ops:rw-          #effective:r--
mask::r--
other::---

T3:
user::rw-
group::---
other::---
```

T3 的暫存目錄與正式目錄位於同一檔案系統，暫存目錄沒有 Default ACL。以下為診斷工具的部分紀錄，`inode` 是檔案索引節點編號；尚未保存完整系統呼叫與權限變更紀錄。

```text
run_id=ACL-1204-T3
stage_create: path=/srv/lab/staging/out.tmp mode=0600 inode=8132
before_replace: path=/srv/lab/reports/current.txt inode=8120
rename_result=0
after_replace: path=/srv/lab/reports/current.txt inode=8132
export_status=SUCCESS
```

CI 只檢查正式目錄的 Default ACL、匯出成功狀態及檔案內容，三個案例均為 PASS。

## 第 1 題｜Linux 權限判讀（40 分）

**A.** 依 T1～T3 的 Access ACL，分別推導三個帳號的有效讀寫權限，並與實測表核對。為什麼 T2 的 `group:ops:rw-` 與寫入結果不同？

**B.** 說明建立時的 mode、umask、Default ACL 與重新命名操作在本題的角色。T3 的 inode 紀錄能證明什麼？是否足以證明發布過程從未執行過其他權限變更？

## 第 2 題｜驗證設計（35 分）

對 REQ-01～REQ-04 分別判定 PASS、FAIL 或 NOT VERIFIED，指出適用範圍。再設計最多兩個可重複的測試流程，涵蓋兩種檔案發布方式及所有帳號的正向與拒絕情境。可以使用隔離 VM、測試帳號、系統呼叫追蹤及唯讀權限查詢；不得以 root 身分代替一般帳號測試、放寬權限政策或修改正式環境。

```text
Test Flow ID:
Initial State / Identity / Directory ACL:
File Creation or Replacement Steps:
Metadata and Actual Access Evidence:
Expected Results / PASS / FAIL Criteria:
Reset and Evidence to Preserve:
```

## 第 3 題｜發布關卡（25 分）

**A.** 根據目前證據選擇 Go、Hold 或 No-Go，區分已觀測的需求違規與尚未確認的實作根因。

**B.** 假設 RD 修正後所有匯出操作仍為 SUCCESS，請提出重新放行所需的獨立回歸證據。另設計一個只在隔離 LAB 使用測試檔案的負向對照，驗證測試能發現權限過度開放，而不只是合法帳號遭拒的情況。

---

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再逐項批改、給分，並解析核心觀念、常見誤區與排查思路。

**公開技術參考：** Linux ACL 手冊 [acl(5)](https://man7.org/linux/man-pages/man5/acl.5.html)、[getfacl(1)](https://man7.org/linux/man-pages/man1/getfacl.1.html)。本題僅依通用概念獨立出題。
