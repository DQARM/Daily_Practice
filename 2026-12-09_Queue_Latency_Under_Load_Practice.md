# 今日技術練習｜2026/12/09

**主題：Network / Performance × Bufferbloat × Tail Latency × 負載下延遲驗證**

**難度：★★★★☆｜預估 10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境｜吞吐量達到 940 Mbps，為什麼維運操作仍然很慢？

你負責驗證企業網路閘道器的新版韌體 V8。當大量背景資料傳輸時，維運系統仍須能快速取得設備回應。RD 認為吞吐量達標、平均延遲很低，就足以證明效能合格。

本題為原創隔離 LAB；所有拓撲、數據、紀錄及門檻均為虛構的專案驗收條件。

```text
Host A ---- Tap A ---- DUT ---- Tap B ---- Host B
                    1 Gbps full duplex
```

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| DUT | Device Under Test；受測設備，本題為網路閘道器。 |
| RTT | Round-Trip Time；往返時間，用於量測探測請求至收到回覆的時間。 |
| p50 / p99 | 50th / 99th Percentile；第 50／99 百分位數，用於描述延遲分布中的不同位置。 |
| Tail Latency | 尾端延遲，用於描述延遲分布中較慢的部分。 |
| Goodput | 有效吞吐量，指接收端實際取得的有效應用資料速率。 |
| Bufferbloat | 緩衝區膨脹，指網路緩衝排隊造成過高延遲的現象。 |
| Queue Occupancy | 佇列占用量，表示指定時刻或統計窗口內佇列所保存的資料量。 |
| Shaping | 流量整形，用於控制流量的送出速率及時序。 |
| Tap / PCAP | Test Access Point / Packet Capture；線路分接點／封包擷取檔，用於觀察線路上的封包。 |
| UDP | User Datagram Protocol；使用者資料包協定，本題用於背景流量及探測請求。 |
| MiB / Mbps | Mebibyte / Megabits per second；1 MiB = 1,048,576 bytes，1 Mbps = 1,000,000 bits/s。 |

## 一、已核准需求

正式測試使用固定端點配置、1 Gbps 全雙工鏈路與背景 UDP 應用資料發送速率 980 Mbps。兩個負載方向分開執行；探測請求與背景流量同方向，探測回覆走反方向。每個案例統計 60 秒，送出 10,000 個不同識別碼的 UDP echo 探測請求，並等待最後一筆的 500 ms 回覆期限結束後收尾。

| ID | Requirement |
|---|---|
| REQ-01 | 正式負載下，兩個方向的背景流量接收端 Goodput 均須達 900 Mbps。 |
| REQ-02 | 正式負載下，兩個方向的探測 RTT p99 均不得超過 30 ms。 |
| REQ-03 | 正式負載下，兩個方向的探測逾時率均不得超過 0.1%。 |
| REQ-04 | 發布前須完成無負載基準、雙方向正式負載及獨立重測，保存有效配置、逐筆探測紀錄、接收端流量數據及可關聯的佇列與封包證據。 |

本專案將 500 ms 內未收到有效回覆的探測計為逾時；RTT 統計只納入期限內收到的有效回覆，採 nearest-rank（最近排名法）。逾時率另行統計。所有速率均以應用資料量計算，非實體線路速率。

## 二、觀測結果

| Case | 背景流量方向／發送速率 | Goodput | 有效回覆數 | 平均 RTT | p50 RTT | p99 RTT |
|---|---|---:|---:|---:|---:|---:|
| T1 | 無背景流量，探測 A→B | — | 10,000 | 3 ms | 3 ms | 4 ms |
| T2 | A→B／980 Mbps | 940 Mbps | 9,998 | 14 ms | 8 ms | 180 ms |
| T3 | B→A／980 Mbps | 935 Mbps | 9,999 | 8 ms | 7 ms | 18 ms |
| T4 | A→B／850 Mbps（診斷用整形） | 850 Mbps | 10,000 | 6 ms | 5 ms | 14 ms |

T4 在 Host A 限制背景流量發送速率，其他配置不變；T4 不屬於正式驗收負載。所有探測統計及 Goodput 均由外部端點工具取得。各案例只執行一次。

DUT 匯出的 T2 診斷摘要如下（佇列占用量為整個測試窗口的最大值，不是逐封包量測）：

```text
run_id=QL-1209-T2 version=V8
egress_port=port_B nominal_link_bps=1000000000
queue_id=Q0 max_occupancy_bytes=8388608
queue_id=Q1 max_occupancy_bytes=32768
probe_traffic_queue=UNKNOWN
```

目前尚未取得完整分類與排程配置、兩端同步 PCAP、逐時刻佇列占用量，也未確認探測流量實際使用哪個佇列。RD 的自動測試只核對正式負載 Goodput、平均 RTT 不超過 30 ms 及探測逾時率，回報 T2、T3 均為 PASS。

---

## 第 1 題｜效能數據與需求判讀（40 分）

**A.** 計算 T2、T3 的探測逾時率，列出分子與分母。分別對 REQ-01～REQ-04 標記 PASS、FAIL 或 NOT VERIFIED，說明平均 RTT、p99 及逾時率各自反映什麼，以及 T4 能否取代 T2 作為驗收證據。

**B.** 假設 8 MiB 資料全部排在某個封包之前，且以固定 1 Gbps 速率連續排空、沒有其他流量插入，估算該封包僅因這些資料產生的等待時間（ms）。能否直接使用這個估算及 Q0 的最大占用量，解釋 T2 的 180 ms p99 RTT 並確認唯一根因？

## 第 2 題｜故障定位與測試設計（40 分）

設計最多兩個可重複的測試流程，區分 H1：DUT 佇列排隊／排程問題；H2：端點發送或接收處理延遲；H3：探測回覆方向的延遲。可使用同步 Tap、端點診斷工具、佇列統計及參考路徑。診斷時可改變負載，但正式驗收須恢復核准配置與 980 Mbps 發送速率。

```text
Test Flow ID:
Version / Direction / Initial State:
Controlled Variables / Diagnostic Change:
Measurement Points / Timestamp Correlation:
Expected Observations under H1 / H2 / H3:
PASS / FAIL Criteria / Evidence to Preserve:
```

## 第 3 題｜發布關卡（20 分）

**A.** 依現有證據選擇 Go、Hold 或 No-Go，區分已觀測的需求違規、尚未完成的驗證及尚未確認的根因。

**B.** 若 RD 修正後平均 RTT 降至 5 ms，列出重新發布所需的證據與判準；另設計一個使用合成探測紀錄副本的負向對照，以檢驗評測機制能否辨識平均延遲合格但尾端延遲超標的情況。

---

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再逐項批改、給分，並解析核心觀念、常見誤區與排查思路。
