# 今日技術練習｜2026/11/29

**主題：5G／O-RAN × Split 7.2x × IQ Compression × EVM**  
**難度：★★★★☆｜預估 10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境｜Fronthaul 流量下降了，為什麼無線訊號品質反而變差？

你負責驗證一組 O-DU 與 O-RU 的下行 IQ 壓縮功能。RD 啟用 9-bit Block Floating Point（BFP）壓縮，希望降低 Fronthaul 頻寬需求。兩端均支援 9-bit 與 14-bit BFP，以及 16-bit 未壓縮模式。

本題為原創隔離 LAB，使用固定測試波形與有線射頻量測。所有數據、門檻與配置都是虛構的產品驗收條件，不代表 O-RAN 或 3GPP 通用限值。

```text
Known IQ test vector
        |
      O-DU (compression)
        |
      Tap-A ---- Fronthaul Switch ---- Tap-B
                                         |
                                    O-RU (decompression)
                                         |
                                     RF Analyzer
```

### 名詞與縮寫速查

| 名詞 | 英文全名／中文意義與用途 |
|---|---|
| O-DU／O-RU | O-RAN Distributed Unit／Radio Unit；分散單元／無線單元，在本題分別負責壓縮傳送及接收解壓縮。 |
| Split 7.2x | 實體層功能切分方式；本題在前傳介面傳輸頻域 IQ 樣本。 |
| IQ | In-phase and Quadrature；同相及正交分量，表示複數訊號。 |
| BFP | Block Floating Point；區塊浮點壓縮，以區塊共用指數及各樣本量化值表示資料。 |
| IQ Width | IQ 位元寬度；本題 9-bit、14-bit 分別指每個 I 或 Q 量化分量的位元數。 |
| PRB | Physical Resource Block；實體資源區塊，用於識別頻域資源配置。 |
| EVM | Error Vector Magnitude；誤差向量幅度，用於量化實際調變符號與參考符號的偏差。 |
| RF／U-plane | Radio Frequency／User Plane；射頻／使用者面，本題分別觀察射頻波形與前傳 IQ 封包。 |
| `eAxC ID`／`sectionId` | extended Antenna-Carrier Identifier／區段識別碼，用來關聯前傳資料流及資源區段。 |
| Tap／PCAP | Test Access Point／Packet Capture；線路分接點／封包擷取檔，用來取得線上傳輸的獨立紀錄。 |

## 一、已核准需求

三種模式使用相同的 256-QAM 波形、PRB 配置、射頻功率及固定有線通道。每次執行 60 秒；9-bit 與 14-bit 的壓縮配置均採本 LAB 支援的動態壓縮標頭模式。比較流量時包含 Fronthaul U-plane 的全部線路開銷，但不包含其他平面的流量。

| ID | Requirement |
|---|---|
| REQ-01 | 9-bit 模式的平均 U-plane 線路速率相對 16-bit 基準至少降低 30%。 |
| REQ-02 | 三種模式的 RF RMS EVM 均不得超過 3.5%。 |
| REQ-03 | 9-bit 與 14-bit 模式中，O-RU 解壓縮後的 IQ 正規化均方根誤差均不得超過 2.0%。 |
| REQ-04 | 發布前須驗證兩種 BFP 模式、壓縮配置切換及重啟後的有效配置，保存獨立 IQ／RF 量測及兩端前傳封包證據。 |

IQ 誤差以同一份已知測試向量為參考，使用相同樣本集合、固定尺度及相同計算方式；RF EVM 則由獨立射頻分析儀量測。兩者不是同一個量測點。每種模式的 IQ 誤差與 RF EVM 擴展量測不確定度均為 ±0.2 個百分點。

## 二、觀測結果

| 量測項目 | 16-bit 未壓縮 | 14-bit BFP | 9-bit BFP |
|---|---:|---:|---:|
| 外部 Tap 平均 U-plane 線路速率 | 2.00 Gbps | 1.84 Gbps | 1.30 Gbps |
| 外部分析器解碼 Tap-B 封包後的 IQ 誤差 | 0.0% | 0.2% | 0.9% |
| O-RU 解壓縮後的內部 IQ Trace 誤差 | 0.0% | 0.3% | 5.7% |
| 獨立 RF Analyzer 的 RMS EVM | 2.0% | 2.1% | 5.9% |
| O-RU 回報的 U-plane 封包遺失／逾時 | 0／0 | 0／0 | 0／0 |

外部 IQ 分析器使用獨立實作的解碼器，尚未以已知答案的 BFP 測試向量完成校準。O-RU 的 IQ Trace 由設備內部匯出，尚未以獨立方法確認擷取位置及尺度。射頻分析儀已校正。

9-bit 模式的一段封包及接收端紀錄如下，數值為本 LAB 的解析後欄位摘要，並非原始協定編碼：

```text
run_id=IQ-1129-09 frame=120 slot=4 symbol=6
Tap-A: eAxC=2 sectionId=17 startPrbu=48 numPrbu=12
       method=BFP iqWidth=9 payload_hash=H71
Tap-B: eAxC=2 sectionId=17 startPrbu=48 numPrbu=12
       method=BFP iqWidth=9 payload_hash=H71
RU:    configured_method=BFP configured_iqWidth=9
       received_packets=OK late_packets=0
```

完整窗口的跨 Tap 序號、資源區段與 payload 核對尚未完成。配置切換及重啟測試尚未執行。RD 表示：「9-bit 壓縮確實節省頻寬，而且沒有丟包或逾時，Fronthaul 功能應可放行。」

---

## 第 1 題｜功能分工與證據判讀（35 分）

**A.** 在本題下行資料路徑中，說明 O-DU、Fronthaul 與 O-RU 各負責什麼；IQ Width 從 16-bit 降為 9-bit，是否表示實際線路速率必然按 9/16 比例下降？

**B.** 計算 9-bit 相對 16-bit 的線路速率降低百分比。依目前證據及量測不確定度，對 REQ-01～REQ-04 標記 PASS、FAIL 或 NOT VERIFIED，並區分暫定觀測與已獨立確認的結果。

**C.** 外部解碼 IQ 誤差、RU 內部 IQ 誤差、RF EVM 與封包遺失計數各能證明什麼？目前是否足以唯一歸因於 O-RU 的 BFP 解壓縮實作？

## 第 2 題｜故障定位與驗證設計（40 分）

設計最多兩個可重複的流程，區分三種假設：H1＝O-DU 壓縮或前傳資料異常；H2＝O-RU 解壓縮或其後續訊號處理異常；H3＝IQ Trace、外部解碼器或尺度關聯有誤。你可以使用已知 IQ 向量、獨立解碼器、兩端 PCAP、RU 診斷介面及 RF Analyzer；不得降低調變階數、放寬驗收門檻或改變射頻功率。

```text
Test Flow ID:
Initial State / Compression Profile:
Controlled Variables / Test Vector:
Measurement Points / Correlation Fields:
Expected Results / PASS / FAIL Criteria:
How to Distinguish H1 / H2 / H3:
Evidence to Preserve:
```

## 第 3 題｜發布關卡（25 分）

**A.** 現階段選擇 Go、Hold 或 No-Go，說明需求符合性與根因確認是否必須同時完成。

**B.** 假設修正後 9-bit RF EVM 為 2.4%，請提出重新發布前的必要回歸證據，涵蓋兩種 BFP 模式、配置切換與重啟。另設計一個只使用合成 IQ 向量或封包副本的負向對照（Negative Control），確認驗證機制能辨識 IQ 數值錯誤但封包數量正常的情況。

---

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再逐項批改、給分，並解析核心觀念、常見誤區與排查思路。

**公開技術參考：** [O-RAN Software Community — Transport Layer and O-RAN Fronthaul Protocol Implementation](https://docs.o-ran-sc.org/projects/o-ran-sc-o-du-phy/en/latest/Transport-Layer-and-ORAN-Fronthaul-Protocol-Implementation_fh.html)。僅作通用概念參考，本題情境及數據均為獨立原創。
