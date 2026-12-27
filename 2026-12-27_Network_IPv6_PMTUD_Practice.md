# 今日技術練習｜2026/12/27

**主題：Network / Performance × IPv6 PMTUD × 大封包傳輸異常**

難度：★★★★☆｜10–15 分鐘｜滿分 100 分｜首輪只出題

## 情境｜Ping 正常，為什麼大型檔案無法上傳？

你負責驗證企業防火牆 V8。設備升級後，客戶端仍能 Ping 遠端伺服器並建立 TCP 連線，但經過低 MTU 路徑時，診斷檔案上傳偶爾逾時。RD 表示小封包連通性測試全部通過，因此建議發布。

本題為原創隔離 LAB，所有拓撲、封包紀錄及驗收門檻均為合成的專案條件。

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| MTU / PMTU | Maximum Transmission Unit / Path MTU；最大傳輸單元／路徑最大傳輸單元，描述單一鏈路及端到端路徑可承載的 IP 封包大小。 |
| PMTUD | Path MTU Discovery；路徑 MTU 探索，用於取得適合目前路徑的封包大小資訊。 |
| ICMPv6 / PTB | Internet Control Message Protocol version 6 / Packet Too Big；IPv6 控制訊息協定／封包過大訊息，PTB 用於回報轉送時的 MTU 限制。 |
| TCP / MSS | Transmission Control Protocol / Maximum Segment Size；傳輸控制協定／最大區段大小，MSS 描述 TCP 端點宣告可接收的資料區段大小。 |
| Echo Request / Reply | 回音請求／回音回覆，Ping 使用的控制訊息。 |
| Retransmission / PMTU Cache | 重傳／路徑 MTU 快取，分別描述再次傳送資料及保存路徑 MTU 資訊的機制。 |
| Goodput / PCAP | 有效資料傳輸率／Packet Capture（封包擷取），用於衡量應用資料交付效率及觀測封包行為。 |
| ip_len / mtu / seq | IPv6 封包總長度／PTB 回報的 MTU／TCP 資料序號，均為本題合成紀錄欄位。 |

## 一、核准需求

拓撲：Client A ── P1 ── DUT ── P2 ── Router R ── P3 ── Server B。

DUT（Device Under Test，受測設備）為透明橋接防火牆，不修改 TCP MSS。P1、P2、P3 均為外部線路擷取點。除 R 至 B 的鏈路可設定為 1500 或 1380 bytes 外，其餘鏈路的 IPv6 MTU 均為 1500 bytes。沒有其他流量、路徑切換或額外封裝。

每次使用新 TCP 連線上傳相同的 20 MB 檔案，測試前清除端點的 PMTU 快取。1 MB = 1,000,000 bytes，1 Mbps = 1,000,000 bits/s。資料封包的 IPv6 標頭為 40 bytes、TCP 標頭為 20 bytes，不含延伸標頭或 TCP 選項。

| ID | Requirement |
|---|---|
| R1 | 兩種 MTU 路徑均須完成 20 次小封包 Ping，成功率為 100%，且 TCP 連線建立成功。 |
| R2 | 兩種 MTU 路徑均須在 15 秒內完成檔案上傳，雜湊一致，Goodput 至少為 12 Mbps。 |
| R3 | 對本 LAB 合法且與既有連線相關的 PTB，DUT 須完整轉送，每筆自 P2 至 P1 的延遲不得超過 100 ms。 |
| R4 | 發布前須在兩種 MTU 路徑的正式配置下各完成至少 10 次獨立測試，保存三點 PCAP、端點及檔案驗證紀錄，並實際驗證 R3。 |

## 二、觀測資料

每個案例只執行一次。所有 Ping 的 IPv6 封包總長度均為 104 bytes。Goodput 的計時自開始上傳至伺服器完成檔案交付；逾時案例於第 30 秒終止。

| Case | 版本／配置 | R 至 B MTU | Ping 成功數 | TCP 交握 | 檔案交付 | 雜湊 |
|---|---|---:|---:|---|---|---|
| T1 | V8 正式 | 1500 | 20/20 | 成功 | 20 MB／8 s | 一致 |
| T2 | V7 正式 | 1380 | 20/20 | 成功 | 20 MB／10 s | 一致 |
| T3 | V8 正式 | 1380 | 20/20 | 成功 | 0 MB／30 s，逾時 | 未取得 |
| T4 | V8 診斷模式 | 1380 | 20/20 | 成功 | 20 MB／9 s | 一致 |

T4 僅在客戶端限制 TCP 資料區段大小為 1200 bytes，不屬正式配置。T1、T4 未產生 PTB。T2 有一筆合法 PTB，在 P2、P1 均有擷取，轉送延遲為 2 ms。

T3 部分合成封包紀錄如下，時間單位為秒。三點擷取均已校時且無漏包，PTB 引用的原始封包已與 TCP 流量核對相符。

```text
0.100 P1 A->B TCP DATA seq=1001 ip_len=1500
0.101 P2 A->B TCP DATA seq=1001 ip_len=1500
0.102 P2 R->A ICMPv6 type=2 code=0 mtu=1380
1.100 P1 A->B TCP DATA seq=1001 ip_len=1500
1.101 P2 A->B TCP DATA seq=1001 ip_len=1500
1.102 P2 R->A ICMPv6 type=2 code=0 mtu=1380
```

`type=2 code=0` 為本題 PTB 的訊息類型及代碼。T3 的完整紀錄確認 P3 未收到上述兩個資料封包，P1 在整次測試期間也未收到任何 PTB；尚未取得 DUT 內部規則命中、封包處理及資源使用紀錄。現行自動評測只檢查 Ping 成功率與 TCP 交握。

---

## 第 1 題｜封包與數據判讀（40 分）

**A.** 計算兩種路徑的 PMTU、不分段傳送時可使用的最大 TCP 資料長度（依本題標頭條件），以及 T1、T2、T4 的 Goodput。說明 T3 的逾時資料應如何納入效能報告。

**B.** 依三點紀錄判讀 T3 的封包及 PTB 流向，區分已確認的異常位置與尚未確認的內部根因。對 V8 的 R1～R4 標記 PASS、FAIL 或 NOT VERIFIED，並說明自動評測結果與完整驗收結果的差異。

## 第 2 題｜故障定位與邊界測試（40 分）

設計最多兩個可重複的測試流程，區分路徑 MTU 限制、DUT 轉送異常及端點 PMTUD 處理異常。至少包含 1379、1380、1381 bytes 三種 IPv6 封包總長度的邊界探測。列出控制變因、初始快取狀態、觀測位置、預期封包事件及驗收判準，並說明 T4 的證據限制。測試僅限隔離 LAB。

## 第 3 題｜發布關卡（20 分）

選擇 Go、Hold 或 No-Go，說明依據。若修正版的 Ping 與 TCP 交握仍全部通過，你需要哪些確認測試及回歸證據才能放行？設計一個只修改合成測試紀錄的負向對照，驗證評測器能否辨識連線建立成功但大型資料傳輸失敗的案例。

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再批改、給分及解析核心觀念、常見誤區與排查思路。

公開技術參考：[RFC 8201 — Path MTU Discovery for IP version 6（2017-07）](https://www.rfc-editor.org/info/rfc8201/)。本題依通用概念獨立出題，驗收門檻並非 RFC 規定。
