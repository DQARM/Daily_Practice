# 今日技術練習｜2026/12/10

**主題：Linux / Security × systemd Sandbox × 服務寫入權限**

**難度：★★★★☆｜預估 10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境

你負責驗證 Linux 設備的報告收集服務。新版 V4 加入 systemd 安全強化設定後，服務可以啟動，卻無法儲存報告。RD 建議將服務的檔案系統限制全部取消。本題為原創隔離 LAB，所有路徑、紀錄及需求均為合成資料。

## 名詞與縮寫速查

| 名詞 | 意義與用途 |
|---|---|
| systemd unit | systemd 單元，用於描述服務及其執行環境。 |
| DAC (Discretionary Access Control) | 自主存取控制，Linux 依身分、檔案權限等資訊管理存取。 |
| Mount namespace | 掛載命名空間，用於提供程序各自的檔案系統掛載視圖。 |
| ProtectSystem | systemd 的檔案系統保護設定，用於限制服務對指定檔案系統範圍的寫入。 |
| ReadWritePaths | systemd 的可寫路徑設定，用於指定服務掛載視圖中的可寫例外。 |
| EROFS / EACCES | Read-only file system / Permission denied；唯讀檔案系統／存取遭拒，為系統呼叫錯誤代碼。 |
| findmnt | 查詢掛載點及掛載選項的 Linux 工具；ro 與 rw 分別表示唯讀與可讀寫。 |
| nsenter | 進入指定程序命名空間的工具；可用於觀察不同掛載視圖。 |

## 一、核准需求

| ID | Requirement |
|---|---|
| R1 | 服務須以非 root 帳號 collector 執行，並能在 /var/lib/collector/reports 建立及更新報告。 |
| R2 | 服務不得寫入 /opt/collector/config，即使該帳號在一般主機環境具有寫入權限。 |
| R3 | 服務須保留 ProtectSystem=strict，且不得新增超出報告目錄所需範圍的可寫例外。 |
| R4 | 發布前須完成服務內正向與負向寫入測試、重啟後重測，並保存有效設定及實際檔案結果。 |

## 二、觀測資料

有效 unit 設定節錄：

```ini
[Service]
User=collector
Group=collector
ProtectSystem=strict
ReadWritePaths=/var/lib/collector/cache
ExecStart=/usr/local/bin/collector
```

兩個目錄皆由 collector 擁有，權限均為 0750；所有父目錄均允許該帳號穿越。底層檔案系統可寫，磁碟空間充足。以下測試均嘗試建立不存在的測試檔，且沒有其他程序修改測試檔。

| Case | 執行環境 | 目標目錄 | 結果 |
|---|---|---|---|
| T1 | 主機環境，collector | reports | 成功 |
| T2 | 主機環境，collector | config | 成功 |
| T3 | V4 服務程序，collector | reports | EROFS |
| T4 | V4 服務程序，collector | config | EROFS |
| T5 | V4 服務程序，collector | cache | 成功 |

主機與服務掛載命名空間的觀測摘要：

```text
host:    /var/lib/collector/reports  rw
service: /var/lib/collector/reports  ro
service: /opt/collector/config     ro
service: /var/lib/collector/cache   rw
```

服務目前正常運行，但尚未完成重啟後重測。cache 例外是舊版已核准的既有設定，R3 只限制本次新增的例外。

## 第 1 題｜證據判讀（35 分）

A. 分別判定 R1～R4 為 PASS、FAIL 或 NOT VERIFIED，說明證據範圍。

B. 為什麼相同帳號在 T1 與 T3 可能得到不同結果？比較 DAC、掛載視圖與錯誤代碼所能提供的證據。單憑服務正常運行能否證明 R1 合格？

## 第 2 題｜修正方案與驗證（40 分）

比較三種候選方案：將 reports 權限改為 0777、取消 ProtectSystem、保留 ProtectSystem 並調整可寫路徑設定。選擇符合需求的方案，寫出預計修改的 unit 設定，並設計最多兩個測試流程，包含執行身分、有效設定、正負向操作、重啟及獨立檔案證據。不得放寬核准需求。

## 第 3 題｜發布關卡（25 分）

假設修正後報告可以建立，但尚未測試更新既有報告與 config 寫入限制。你會選擇 Go、Hold 或 No-Go？說明判斷依據，以及重新放行需要的證據。另說明如何避免把主機環境的測試結果誤當成服務內的驗證結果。

**作答方式：** 請在本題對話分支回答第 1～3 題，作答後再批改及解析。
