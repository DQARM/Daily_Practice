# 今日技術練習｜2026/12/29

**主題：5G/O-RAN × NR Carrier Aggregation × SCell 啟用與排程驗證**

難度：★★★★☆｜10–15 分鐘｜滿分 100 分｜首輪只出題

## 情境｜手機顯示 5G+，就代表雙載波真的有在傳資料嗎？

你負責驗證 5G SA 基地台 V6 的下行雙載波聚合（2CC CA）功能。RD 以手機的 5G+ 圖示及 RRC 設定完成事件判定 CA 成功，準備發布。QA 發現部分支援目標頻段組合的手機，下載速度與單載波相近。

本題為原創隔離、有線射頻 LAB；裝置、紀錄、數據與門檻均為合成專案條件，非 3GPP 通用驗收門檻。

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| NR / SA | New Radio / Standalone；5G 新無線電／獨立組網，本題採 NR 與 5G 核心網路。 |
| UE / gNB | User Equipment / gNodeB；使用者設備／5G NR 基地台，分別為無線連線的兩端。 |
| CA / CC | Carrier Aggregation / Component Carrier；載波聚合／組成載波，用於組合多個載波資源。 |
| PCell / SCell | Primary Cell / Secondary Cell；主服務小區／次服務小區，為 CA 中不同角色的服務小區。 |
| Band Combination | 頻段組合，描述 UE 支援的載波頻段及相關能力組合。 |
| RRC | Radio Resource Control；無線資源控制，用於建立及調整無線連線配置。 |
| MAC CE | Medium Access Control Control Element；媒體存取控制元素，用於傳遞 MAC 層控制資訊。 |
| Scheduler / PDSCH | 排程器／Physical Downlink Shared Channel（實體下行共享通道），用於分配及承載下行傳輸資源。 |
| HARQ | Hybrid Automatic Repeat Request；混合式自動重傳請求，用於無線資料傳輸的錯誤恢復。 |
| Goodput / DL | 有效資料傳輸率／Downlink（下行），本題以應用端實際收到的有效資料計算。 |

## 一、核准需求

拓撲：流量伺服器 ── 5G Core ── gNB（PCell：n78；SCell：n78，另一個不重疊載波）── UE。

UE-A、B、C 均已確認支援本 LAB 的確切頻段、頻寬與雙載波組合；UE-D 只支援單載波運行，不支援目標組合。四台 UE 均支援 5G SA。各案例以單一 UE、相同射頻條件及持續飽和的下行流量執行。核心網路及伺服器容量均足夠。SCell 初始為未啟用，未使用 RRC 直接啟用或休眠功能。測試期間不啟用自動 SCell 停用計時器。

| ID | Requirement |
|---|---|
| R1 | 支援目標組合的 UE 須完成 SCell 配置，並在高負載開始後 100 ms 內完成 SCell 啟用。 |
| R2 | 對支援目標組合的 UE，固定 10 秒觀測窗內，SCell 的 MAC 新資料位元組占比須至少 20%，且應用層 Goodput 須較同一 UE 的單載波基準提高至少 30%。 |
| R3 | 不支援目標組合的 UE 不得被配置該 SCell，須維持單載波服務，且 Goodput 至少 80 Mbps。 |
| R4 | 發布前須針對四種 UE 各完成至少 10 次獨立測試，全部符合適用需求，並保存 UE 能力、RRC、MAC、逐載波傳輸及應用端證據。 |

## 二、觀測資料

每個案例只執行一次；高負載開始時為 t=0。流量統計窗固定為 t=100 ms 至 t=10100 ms，不因啟用事件而改變。單載波基準已在相同 UE、射頻及流量條件下獨立測得。所有 MB 均為十進位（1 MB = 1,000,000 bytes）。

| Case | UE | SCell RRC 配置完成 | 啟用 MAC CE 已送出 | UE 啟用完成時間 | UI 圖示 |
|---|---|---|---|---|---|
| T1 | A | 是 | 是 | 45 ms | 5G+ |
| T2 | B | 是 | 否 | 未啟用 | 5G+ |
| T3 | C | 是 | 是 | 70 ms | 5G+ |
| T4 | D | 否 | 否 | 不適用 | 5G |

| Case | PCell MAC 新資料 (MB) | SCell MAC 新資料 (MB) | 應用端有效資料 (MB) | 單載波基準 (Mbps) |
|---|---:|---:|---:|---:|
| T1 | 105 | 75 | 170 | 100 |
| T2 | 135 | 0 | 125 | 100 |
| T3 | 145 | 0 | 135 | 110 |
| T4 | 125 | 0 | 115 | 90 |

MAC 統計只計首次成功交付的 MAC SDU（Service Data Unit，服務資料單元）位元組，不重複計入 HARQ 重傳，也不等同於應用端有效資料量。UE 啟用狀態已由獨立測試儀與 UE 紀錄交叉確認。T3 尚未取得 SCell 的通道品質、排程候選與資源分配紀錄。

現行自動評測器：對支援 CA 的 UE 只檢查 RRC 配置完成及 5G+ 圖示；對不支援者只檢查未配置 SCell 及 5G 圖示。

## 第 1 題｜跨層證據與數據判讀（40 分）

**A.** 計算 T1～T4 的應用層 Goodput、SCell MAC 新資料占比與相對單載波基準的 Goodput 增幅，列出計算式。

**B.** 逐一判定各案例是否符合適用的 R1～R3，比較自動評測與完整契約的通過率，並對 R1～R4 標記 PASS、FAIL 或 NOT VERIFIED，說明證據範圍。區分 T2、T3 的已知異常階段與尚未確認的根因。

## 第 2 題｜故障定位與測試策略（40 分）

設計最多兩個可重複的測試流程，區分 UE 能力不符、SCell 配置／啟用異常、啟用後排程異常與射頻品質限制。列出控制變因、觀測位置、必要紀錄、事件關聯方式及驗收判準。說明如何避免把 4G CA、雙連線或單純的 5G 圖示當成 NR CA 成功證據。

## 第 3 題｜發布關卡（20 分）

選擇 Go、Hold 或 No-Go，說明依據。若修正版的所有支援 UE 都顯示 SCell 已啟用，還需要哪些獨立回歸證據才能放行？設計一個只修改合成測試紀錄的負向對照，驗證評測器是否能辨識配置成功但次載波沒有實際承載資料的案例。

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再批改、給分及解析核心觀念、常見誤區與排查思路。

公開延伸參考：3GPP TS 38.321 — NR; Medium Access Control (MAC) protocol specification、TS 38.331 — NR; Radio Resource Control (RRC); Protocol specification，均選用 Release 18 V18.6.0（2025-07）；[MAC 官方出版資訊](https://portal.etsi.org/webapp/workprogram/Report_WorkItem.asp?WKI_ID=75312)、[RRC 官方出版資訊](https://portal.etsi.org/webapp/WorkProgram/Report_WorkItem.asp?WKI_ID=75305)。本題依通用概念獨立出題，並非官方一致性試題。
