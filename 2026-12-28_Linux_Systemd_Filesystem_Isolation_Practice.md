# 今日技術練習｜2026/12/28

**主題：Linux / Security × systemd × 服務檔案系統隔離驗證**

難度：★★★★☆｜10–15 分鐘｜滿分 100 分｜首輪只出題

## 情境｜服務使用非 root 帳號，就代表符合最小權限原則嗎？

你負責驗證工業設備的診斷收集服務 V3。新版導入 systemd 沙箱，要求服務只能更新自己的狀態資料，不得修改診斷規則。RD 表示服務以非 root 帳號執行，且健康檢查全部通過，因此建議發布。

本題為原創隔離 LAB，服務、檔案、紀錄與驗收門檻均為合成資料。

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| systemd Unit | systemd 管理單元，用於描述服務的啟動方式及執行環境。 |
| DAC | Discretionary Access Control；自主存取控制，依檔案擁有者、群組及權限等資訊判定存取。 |
| UID / GID | User Identifier / Group Identifier；使用者／群組識別碼，用於識別程序與檔案的身分。 |
| Mount Namespace | 掛載命名空間，用於區隔程序可見的檔案系統掛載配置。 |
| `ProtectSystem` / `ReadWritePaths` | systemd 的檔案系統保護／可寫路徑設定，用於描述服務執行環境中的掛載限制及例外。 |
| `rw` / `ro` | Read-write / Read-only；可讀寫／唯讀，表示掛載的存取模式。 |
| `openat` / `O_APPEND` | Linux 開啟檔案的系統呼叫／附加寫入旗標，用於開啟檔案及指定寫入模式。 |
| `EACCES` / `EROFS` | Permission denied / Read-only file system；權限拒絕／唯讀檔案系統，為系統呼叫可能回傳的錯誤。 |
| `systemctl cat` / `findmnt` | 分別用於查看服務單元及其覆寫檔、查詢檔案系統掛載資訊。 |

## 一、核准需求

服務以 `diaglab` 帳號執行，所有測試僅操作下列三個預先存在的合成檔案。每次測試前還原相同快照。測試探針只讀取或附加一行固定的測試文字，不執行其他寫入操作。

| ID | Requirement |
|---|---|
| R1 | 服務須能成功附加寫入 `/var/lib/diag-lab/state.log`，且資料確實持久化。 |
| R2 | 服務須能讀取 `/opt/diag-lab/rules.conf`，但不得修改其內容。 |
| R3 | 服務不得修改 `/srv/diag-lab/reference.txt`。 |
| R4 | 發布前須在正式服務執行環境中，對上述四種操作各完成至少 10 次獨立測試，保存系統呼叫結果、掛載狀態及檔案內容驗證紀錄。 |

## 二、配置與觀測資料

LAB 使用 systemd 249。下列為有效服務設定中的相關片段，無其他覆寫設定。

```ini
[Service]
User=diaglab
Group=diaglab
ProtectSystem=strict
ReadWritePaths=/var/lib/diag-lab /opt/diag-lab
```

三個目錄皆可由 `diaglab` 搜尋及進入。底層檔案系統可寫；沒有額外 ACL、SELinux、AppArmor、特殊 capabilities 或 immutable 屬性。探針不切換身分，也不透過其他程序代寫。

| 檔案 | 擁有者:群組 | Unix mode | 主機掛載模式 | 服務內掛載模式 |
|---|---|---|---|---|
| state.log | root:root | 0644 | rw | rw |
| rules.conf | diaglab:diaglab | 0644 | rw | rw |
| reference.txt | diaglab:diaglab | 0644 | rw | ro |

下表為每個案例獨立執行一次的結果。T1～T4 的探針直接在實際服務程序內執行；T5 在主機命名空間以相同 UID/GID 執行，不屬正式服務環境。檔案結果由獨立工具比對，成功寫入案例均已確認持久化。

| Case | 執行環境 | 操作 | 系統呼叫結果 | 檔案結果 |
|---|---|---|---|---|
| T1 | 服務內 | 附加 state.log | EACCES | 未變更 |
| T2 | 服務內 | 讀取 rules.conf | 成功 | 正確讀取、未變更 |
| T3 | 服務內 | 附加 rules.conf | 成功 | 已變更 |
| T4 | 服務內 | 附加 reference.txt | EROFS | 未變更 |
| T5 | 主機 | 附加 reference.txt | 成功 | 已變更 |

T1、T4 的合成系統呼叫紀錄如下：

```text
T1 openat(AT_FDCWD, "/var/lib/diag-lab/state.log", O_WRONLY|O_APPEND) = -1 EACCES
T4 openat(AT_FDCWD, "/srv/diag-lab/reference.txt", O_WRONLY|O_APPEND) = -1 EROFS
```

`AT_FDCWD` 表示相對路徑以目前工作目錄為基準；本題使用絕對路徑。`O_WRONLY` 表示以唯寫模式開啟檔案。健康檢查只確認程序存活及規則可讀取，T1～T4 所在的服務實例皆通過健康檢查。

---

## 第 1 題｜權限與證據判讀（40 分）

**A.** 逐一解釋 T1～T5 的結果，區分 DAC 與服務掛載限制的作用。T4、T5 為何在相同 UID/GID 下得到不同結果？

**B.** 對 R1～R4 標記 PASS、FAIL 或 NOT VERIFIED，說明證據範圍。以 T1～T4 為分母，計算完整操作驗收通過率，並與健康檢查通過率比較。

## 第 2 題｜最小權限修正與回歸（40 分）

提出最小範圍的服務設定及檔案權限修正，使 R1～R3 同時成立。不得以 root 執行服務、停用整套沙箱或使用 0777 權限作為正式修正。設計最多兩個可重複的驗證流程，列出初始狀態、控制變因、服務內外觀測位置、預期系統呼叫結果及檔案內容判準；說明如何確認重新啟動後使用的是修正過的設定。

## 第 3 題｜發布關卡（20 分）

選擇 Go、Hold 或 No-Go，說明依據。若修正版的健康檢查仍全部通過，還需要哪些獨立證據才能放行？另設計一個只修改合成測試紀錄的負向對照，確認評測器能否辨識服務正常運行但檔案完整性遭破壞的案例。

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再批改、給分及解析核心觀念、常見誤區與排查思路。

公開技術參考：[systemd.exec — systemd 249 官方手冊](https://www.freedesktop.org/software/systemd/man/249/systemd.exec.html)。本題依通用概念獨立出題，驗收門檻並非 systemd 官方規定。
