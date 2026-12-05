# 今日技術練習｜2026/12/05

**主題：5G／O-RAN × HARQ × Initial BLER × Residual BLER**

**難度：★★★★☆｜預估 10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境｜初次解碼錯誤率從 10% 降到 2%，為什麼最終交付結果反而退步？

你負責驗證 O-DU（O-RAN Distributed Unit，分散單元）的下行排程器新版韌體。使用同一台 O-RU（O-RAN Radio Unit，無線單元）與獨立 UE 模擬器，在固定有線射頻通道下比較基準版本 A 與候選版本 B。

本題為原創隔離 LAB，所有數據、日誌與門檻皆為虛構的產品驗收條件，不代表 3GPP 或 O-RAN 通用限值。

```text
O-DU A/B ── Fronthaul ── O-RU ── RF channel ── UE emulator
  Scheduler trace                              CRC / feedback trace
```

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| HARQ | Hybrid Automatic Repeat Request；混合自動重傳請求，用於結合錯誤控制與重傳機制。 |
| TB | Transport Block；傳輸區塊，是本題統計的資料單位。 |
| BLER | Block Error Rate；區塊錯誤率，描述未成功解碼的區塊比例。 |
| Initial / Residual BLER | 初次／最終殘餘區塊錯誤率，分別對應初次傳輸及規定重傳流程結束後的結果。 |
| CRC | Cyclic Redundancy Check；循環冗餘檢查，用來檢查解碼資料的完整性。 |
| ACK / NACK | Acknowledgement / Negative Acknowledgement；肯定／否定確認，用於回報接收結果。 |
| UE / RF | User Equipment / Radio Frequency；使用者設備／射頻，本題使用 UE 模擬器觀察接收結果。 |
| MCS | Modulation and Coding Scheme；調變與編碼方案，用於描述傳輸配置。 |
| HARQ Process ID / NDI / RV | HARQ 程序識別碼／New Data Indicator（新資料指示）／Redundancy Version（冗餘版本），用於描述及關聯傳輸紀錄。 |
| `tb_id` / `run_id` | 本 LAB 自訂的區塊及測試識別碼，用於跨量測點核對事件，並非空中介面原生欄位。 |

## 一、已核准需求

每個版本各傳送 1,000 個不同的 TB，固定 TB 大小、MCS、資源配置、射頻功率及通道條件。每個初次解碼失敗的 TB 最多允許一次 HARQ 重傳，必須在初次傳輸後 8 ms 內開始重傳。此為本 LAB 專用測試設定。測試窗口已收尾，沒有未完成的 TB；不計入上層協定重傳。

| ID | Requirement |
|---|---|
| REQ-01 | Initial BLER 不得超過 10%。 |
| REQ-02 | Residual BLER 不得超過 0.2%。 |
| REQ-03 | 每個初次解碼失敗的 TB 均須在規定時間內開始一次重傳。 |
| REQ-04 | 發布前須保存兩端逐 TB 傳輸與回饋紀錄、有效配置，並完成獨立重測及跨端事件關聯。 |

## 二、實測結果

下表為獨立 UE 模擬器的完整統計。初次失敗均產生 NACK，無回饋缺失；實際重傳時間已透過同步的外部射頻量測核對。未重傳與重傳解碼失敗的 TB 互不重疊。

| 觀測項目 | 版本 A | 版本 B |
|---|---:|---:|
| 不同 TB 總數 | 1,000 | 1,000 |
| 初次解碼成功 | 900 | 980 |
| 初次解碼失敗 | 100 | 20 |
| 8 ms 內開始重傳 | 100 | 12 |
| 重傳解碼成功 | 99 | 10 |
| 重傳解碼失敗 | 1 | 2 |
| 至窗口結束仍未重傳 | 0 | 8 |

版本 B 的兩筆事件節錄如下，時間為同一測試時鐘的相對毫秒數：

```text
run_id=HARQ-1205-B
UE: t=100.0 tb_id=417 pid=3 ndi=1 rv=0 crc=FAIL
UE: t=102.0 tb_id=417 feedback=NACK
DU: t=102.0 pid=3 feedback=NACK
UE: t=106.0 tb_id=417 pid=3 ndi=1 rv=2 crc=PASS
UE: t=200.0 tb_id=622 pid=5 ndi=0 rv=0 crc=FAIL
UE: t=202.0 tb_id=622 feedback=NACK
DU: t=202.0 pid=5 feedback=NACK
UE: t=208.0 tb_id=622 retransmission_seen=NO
```

DU 紀錄為部分節錄，尚未取得完整排程決策、資源可用性及 Fronthaul 紀錄，也未完成獨立重測。CI 只檢查 Initial BLER，兩個版本均為 PASS。RD 認為 B 的 Initial BLER 明顯改善，可以發布。

## 第 1 題｜數據與協定判讀（40 分）

**A.** 分別計算 A、B 的 Initial BLER、Residual BLER、初次失敗後的重傳執行率，以及已執行重傳的解碼成功率。列出每項分子與分母。

**B.** 解釋兩筆事件中的 HARQ Process ID、NDI、RV 與 CRC 的意義。僅憑 Process ID 是否足以跨整個測試窗口識別唯一 TB？本題是否足以認定最終未成功的 TB 等同於應用層封包遺失？

## 第 2 題｜故障定位與驗證設計（35 分）

對 REQ-01～REQ-04 各標記 PASS、FAIL 或 NOT VERIFIED，指出證據及適用範圍。再設計最多兩個可重複的測試流程，區分排程決策、回饋處理及前傳／射頻傳輸問題。可使用獨立 UE 模擬器、兩端封包擷取及排程診斷；不得放寬門檻、增加允許的重傳次數或改變正式驗收通道條件。

```text
Test Flow ID:
Version / Initial State / Controlled Variables:
Test Steps:
Observation Points / Event Correlation:
PASS / FAIL Criteria:
Evidence to Preserve:
```

## 第 3 題｜發布關卡（25 分）

**A.** 選擇 Go、Hold 或 No-Go，說明已確認的需求違規與尚未確認的唯一根因。

**B.** 若修正後 Initial BLER 仍為 2%，你會要求哪些獨立回歸證據？設計一個只使用合成紀錄副本的負向對照（Negative Control），確認評測機制能辨識初次 BLER 合格但重傳流程未完成的情況。

---

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再逐項批改、給分，並解析核心觀念、常見誤區與排查思路。

**公開技術參考：** [3GPP TS 38.321 V17.0.0（Release 17，2022-05），NR MAC protocol specification](https://www.etsi.org/deliver/etsi_ts/138300_138399/138321/17.00.00_60/ts_138321v170000p.pdf)。本題僅使用通用概念獨立出題。
