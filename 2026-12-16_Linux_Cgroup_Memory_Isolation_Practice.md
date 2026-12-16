# 今日技術練習｜2026/12/16

**主題：Linux / Security × cgroup v2 × 記憶體資源隔離**

難度：★★★★☆｜10–15 分鐘｜滿分 100 分｜首輪只出題

## 情境｜服務沒有崩潰，就代表資源隔離有效嗎？

你負責驗證 Linux 設備的診斷平台 V5。管理服務 manager 與報告產生程序 worker 使用不同的 cgroup。新版加入記憶體限制，希望單一報告工作耗盡資源時，不影響管理服務。RD 認為只要管理服務仍在運行、主機沒有重新啟動，就可通過驗收。

本題為原創隔離 LAB，使用合成工作負載、設定及紀錄，所有門檻均為專案自訂需求。

## 名詞與縮寫速查

| 名詞 | 意義與用途 |
|---|---|
| cgroup v2 (Control Group version 2) | 第二版控制群組，Linux 用於管理程序群組的資源及統計。 |
| memory.current | 群組及其下層群組目前的記憶體使用量，單位為 bytes。 |
| memory.high / memory.max | 記憶體節流門檻／硬性限制，用於設定不同層級的資源控制。 |
| Reclaim / Throttling | 記憶體回收／節流，用於描述核心回收資源及限制程序執行的行為。 |
| OOM (Out of Memory) | 記憶體不足；OOM killer 為核心在特定記憶體不足情況下選擇並終止程序的機制。 |
| memory.events / memory.events.local | 記憶體事件計數；前者包含下層群組事件，後者僅統計本層事件。 |
| high / max / oom / oom_kill | 分別記錄超過 high 而節流回收、即將超過 max、符合計數條件的配置不足事件及遭 OOM killer 終止的程序數。 |
| PID / p99 | Process Identifier（程序識別碼）／第 99 百分位數，本題用於追蹤程序與管理請求延遲。 |
| MiB | Mebibyte，1 MiB = 1,048,576 bytes。 |

## 一、核准需求

主機具有 4 GiB RAM（Random Access Memory，隨機存取記憶體），使用 cgroup v2，停用 swap（交換空間）。manager 與 worker 是同層的葉節點群組，沒有其他子群組。每次測試從相同初始狀態開始，統計 60 秒。

| ID | Requirement |
|---|---|
| R1 | worker 的有效 memory.high 為 384 MiB、memory.max 為 512 MiB，且不得取消限制。 |
| R2 | 正常工作須完成，且不得有 worker 程序遭 OOM killer 終止。 |
| R3 | 正常與超額工作負載下，manager 均不得重啟；1,000 筆管理請求必須全部成功，p99 不得超過 50 ms。 |
| R4 | 超額負載下 worker 可受節流或被終止，但平台須在測試結束前回報工作失敗，且不得發布不完整報告。 |
| R5 | 發布前須完成正常與超額負載的獨立重測，保存有效限制、事件差值、程序及外部請求紀錄。 |

## 二、觀測資料

有效 cgroup 設定節錄，所有數值皆為 bytes，max 字串代表未設定該上限：

```text
/lab                 memory.high=max       memory.max=max
/lab/manager         memory.high=max       memory.max=1073741824
/lab/worker          memory.high=402653184 memory.max=536870912
```

每個案例均送出 1,000 筆管理請求，p99 只統計成功請求。正常工作 T1 的報告內容已獨立核對完整。超額工作 T2、T3 使用相同合成輸入，T3 只修改 worker 的兩個限制為 max，作為診斷對照，不屬正式驗收配置。

| Case | 工作負載 | 管理成功數 | p99 | manager 重啟數 | worker 最終工作狀態 | 發布不完整報告 |
|---|---|---:|---:|---:|---|---|
| T1 | 正常 | 1000 | 12 ms | 0 | SUCCESS | 否 |
| T2 | 超額 | 1000 | 92 ms | 0 | FAILED | 否 |
| T3 | 超額、取消限制 | 980 | 160 ms | 0 | SUCCESS | 否 |

下表為各案例測試前後的 memory.events.local 差值；群組未重建，計數未重設。

| Case | 群組 | high | max | oom | oom_kill |
|---|---|---:|---:|---:|---:|
| T1 | worker | 0 | 0 | 0 | 0 |
| T2 | worker | 840 | 62 | 1 | 1 |
| T2 | manager | 0 | 0 | 0 | 0 |
| T3 | worker | 0 | 0 | 0 | 0 |

T2 另觀測到 /lab 的 memory.events 中 oom_kill 增加 1，但 memory.events.local 中 oom_kill 未增加。尚未取得逐時刻的記憶體、CPU（Central Processing Unit，中央處理器）、儲存裝置等待時間與完整核心紀錄。各案例僅執行一次。

## 第 1 題｜數據與需求判讀（40 分）

**A.** 將 worker 的兩個限制換算為 MiB，分別判定 R1～R5 為 PASS、FAIL 或 NOT VERIFIED，說明證據範圍。另計算 T2、T3 的管理請求成功率。

**B.** 解讀 T2 的 high、max、oom、oom_kill 差值及父群組的兩種事件統計。能否認定父群組又有一個程序遭終止？能否從這些計數確認 manager 的延遲超標只有一種根因？

## 第 2 題｜隔離驗證與故障定位（40 分）

設計最多兩個可重複的測試流程，區分 worker 的記憶體資源控制、共用 CPU 或儲存裝置競爭，以及 manager 自身處理延遲等假設。列出控制變因、量測點、時間關聯方式、預期觀測與驗收判準。僅能在隔離 LAB 使用有上限且可停止的合成工作負載；正式驗收不得取消 worker 的限制。

## 第 3 題｜發布關卡（20 分）

選擇 Go、Hold 或 No-Go，說明依據。若 RD 提議取消 memory.high 和 memory.max，你如何評估此方案？列出修正版重新放行所需的獨立回歸證據，並說明如何驗證自動評測能辨識「程序仍存活但服務延遲超標」的情況。

**作答方式：** 請在本題對話分支回答第 1～3 題，作答後再批改、給分及解析核心觀念、常見誤區與排查思路。

公開技術參考：[Linux Kernel Documentation — Control Group v2（Linux 6.8）](https://www.kernel.org/doc/html/v6.8/admin-guide/cgroup-v2.html)。本題依通用概念獨立出題。
