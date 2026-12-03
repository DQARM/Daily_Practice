# 今日技術練習｜2026/12/03

**主題：Network / Performance × TCP Receive Window × BDP × 單連線效能**  
**難度：★★★★☆｜預估 10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境｜四條 TCP 連線合計超過 800 Mbps，為什麼單條只有 202 Mbps？

你負責驗證企業 WAN 閘道器的 TCP 傳輸效能。兩台 Linux 測試主機透過受測設備（DUT）及固定延遲的網路模擬器連線。RD 認為 UDP 效能正常，且增加 TCP 平行連線後總吞吐量達標，因此建議發布。本題為原創隔離 LAB，所有數據與門檻均為虛構的專案條件，並非 RFC 通用驗收標準。

```text
Host A ---- Tap A ---- DUT ---- WAN emulator ---- Tap B ---- Host B
                       Bottleneck: 1 Gbps
                       Baseline RTT: 40 ms
```

### 名詞與縮寫速查

| 名詞 | 英文全名／中文意義與用途 |
|---|---|
| TCP／UDP | Transmission Control Protocol／User Datagram Protocol；傳輸控制協定／使用者資料包協定，本題的兩種測試傳輸協定。 |
| RTT | Round-Trip Time；往返時間，用於描述資料與回應之間的時間尺度。 |
| BDP | Bandwidth-Delay Product；頻寬延遲乘積，用於描述網路路徑在指定速率下的在途資料量。 |
| RWND／CWND | Receive Window／Congestion Window；接收視窗／壅塞視窗，分別描述接收端通告的流量控制限制及傳送端的壅塞控制限制。 |
| Window Scaling | 視窗縮放，TCP 在建立連線時協商的視窗欄位擴充機制。 |
| Socket Buffer | 通訊端緩衝區，用於保存等待傳送或應用程式讀取的資料。 |
| Goodput／Retransmission | 有效吞吐量／重傳，分別描述接收端有效應用資料速率及資料再次傳送的行為。 |
| Tap／PCAP | Test Access Point／Packet Capture；線路分接點／封包擷取檔，用於觀察實際線路上的封包。 |
| MiB／Mbps | Mebibyte／Megabits per second；1 MiB = 1,048,576 bytes，1 Mbps = 1,000,000 bits/s。 |

## 一、已核准需求

| ID | Requirement |
|---|---|
| REQ-01 | 在固定 RTT 40 ms 的指定端點配置下，A→B 與 B→A 各自的單 TCP 連線 Goodput 均須達 850 Mbps。 |
| REQ-02 | A→B 四條平行 TCP 連線的合計 Goodput 須達 800 Mbps。 |
| REQ-03 | A→B 與 B→A 各自的 UDP 測試，以 900 Mbps 應用資料速率發送，封包遺失率不得超過 0.01%。 |
| REQ-04 | 發布前須保存兩方向的獨立接收端數據、端點有效配置、TCP 視窗與重傳證據，以及可關聯至同一版本的重測紀錄。 |

各測試依序執行，不同方向不會同時傳輸。每次測試 65 秒，排除前 5 秒後統計剩餘 60 秒；應用程式使用記憶體產生與接收資料。指定端點配置是產品交付範圍的一部分，診斷時可暫時改變，但不得將診斷配置的結果冒充原配置的驗收結果。

## 二、實測數據

| 測試 | 方向 | 接收端 Goodput | 其他觀測 |
|---|---|---:|---|
| T1：UDP | A→B | 900 Mbps | 遺失 0.00% |
| T2：UDP | B→A | 900 Mbps | 遺失 0.00% |
| T3：單 TCP | A→B | 202 Mbps | RTT 40 ms |
| T4：四 TCP | A→B | 804 Mbps | 個別為 201、200、202、201 Mbps |
| T5：單 TCP | B→A | 900 Mbps | RTT 40 ms |

UDP 速率顯示值已四捨五入。TCP 量測窗口內，兩端 CPU 均低於 45%，無已知背景流量。下列為傳送端診斷工具每秒取樣所得的範圍摘要，視窗值均已換算成 bytes，並非 TCP 標頭的原始欄位。

```text
T3 A -> B:
  peer_advertised_rwnd_bytes = 1000000..1048576
  cwnd_bytes                 = 4800000..6200000
  retransmitted_segments     = 3
  rtt_ms                     = 39.8..40.2

T5 B -> A:
  peer_advertised_rwnd_bytes = 6291456..8388608
  cwnd_bytes                 = 5000000..6900000
  retransmitted_segments     = 4
  rtt_ms                     = 39.8..40.2
```

已保存接收端原始 Goodput 數據；但尚未取得兩端完整的 TCP 握手與 ACK 封包、每條 socket 的實際緩衝區設定、應用程式讀取速率及 DUT 的完整封包處理紀錄，也尚未執行獨立重測。CI 只檢查 UDP 遺失率及四連線總吞吐量，結果全部 PASS。

## 第 1 題｜計算與證據判讀（40 分）

**A.** 計算 1 Gbps、40 ms 路徑的 BDP（bits、bytes、MiB）。若單條 TCP 的有效在途資料量始終限制在 1 MiB，且 RTT 為 40 ms，估算理想的視窗限制速率（Mbps），並與 T3 比較。要達到 850 Mbps，理想情況至少需要多少在途資料量？

**B.** 對 REQ-01～REQ-04 分別標記 PASS、FAIL 或 NOT VERIFIED，說明證據與適用範圍。T4 能否取代 T3 的驗收？T3 的 RWND、CWND 與重傳數又能否證明 DUT 是唯一瓶頸？

## 第 2 題｜故障定位與驗證設計（40 分）

設計最多兩個可重複的測試流程，區分 H1：接收端緩衝區／應用程式行為限制；H2：DUT 或路徑上的 TCP 處理異常；H3：傳送端供應資料或壅塞控制限制。可使用已授權的隔離 LAB、外部 Tap、端點診斷工具、參考路徑及可還原的端點設定。維持指定 RTT、流量方向、量測窗口及正式驗收門檻。

```text
Test Flow ID:
Initial State / Controlled Variables:
Diagnostic Change and Reference Condition:
Measurement Points / Evidence:
Expected Observations under H1 / H2 / H3:
PASS / FAIL Criteria / Configuration Restore:
```

## 第 3 題｜發布關卡（20 分）

**A.** 選擇 Go、Hold 或 No-Go，區分已觀測的效能違規、待完成的驗證與尚未確認的根因。

**B.** 假設 RD 修改端點設定後四連線合計達 920 Mbps，請列出重新放行所需的獨立證據與判準，並說明如何區分產品正式配置的修正與僅限測試環境的參數調整。

---

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再逐項批改、給分，並解析核心觀念、常見誤區與排查思路。

**公開技術參考：** [RFC 6349 — Framework for TCP Throughput Testing（2011 年 8 月，Informational）](https://www.rfc-editor.org/info/rfc6349/)。本題僅使用通用概念獨立出題。
