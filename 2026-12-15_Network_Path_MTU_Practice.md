# 今日技術練習｜2026/12/15

**主題：Network / Performance × Path MTU Discovery × TCP 傳輸異常**

難度：★★★★☆｜10–15 分鐘｜滿分 100 分｜首輪只出題

## 情境｜Ping 正常、TCP 連線成功，為什麼檔案傳不完？

你負責驗證企業防火牆新版韌體 V6。客戶端可以連線至檔案伺服器，但上傳大型檔案時發生逾時。RD 認為 Ping 與 TCP 連線測試皆通過，應該不是防火牆問題。本題為原創隔離 LAB，拓撲、數據及驗收門檻均為合成資料。

```text
Client A ── P1 ── [DUT] ── P2 ── [Router R] ── P3 ── Server B
          MTU 1500       MTU 1500            MTU 1400
```

三個觀測點 P1、P2、P3 均使用外部線路封包擷取設備。所有鏈路為 100 Mbps 全雙工，測試期間沒有其他流量。

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| DUT | Device Under Test；受測設備，本題為防火牆。 |
| MTU / PMTU | Maximum Transmission Unit / Path MTU；最大傳輸單元／路徑最大傳輸單元，用於描述單一鏈路或端到端路徑可承載的 IP 封包大小。 |
| PMTUD | Path MTU Discovery；路徑 MTU 探索，用於取得路徑的封包大小資訊。 |
| DF | Don't Fragment；IPv4 標頭中的禁止分片旗標。 |
| ICMP | Internet Control Message Protocol；網際網路控制訊息協定，用於傳遞診斷及網路錯誤資訊。Type 3 Code 4 表示需要分片但 DF 已設定。 |
| MSS | Maximum Segment Size；最大區段大小，描述 TCP 區段的資料承載量，不包含 IP 與 TCP 標頭。 |
| TCP SYN / ACK | Transmission Control Protocol；傳輸控制協定。SYN 為同步旗標，ACK 為確認旗標，用於連線建立及傳輸確認。 |
| Retransmission / PCAP | 重傳／Packet Capture（封包擷取）；分別描述再次傳送資料及保存線路封包的方式。 |
| ip_len / tcp_payload / next_hop_mtu | IP 封包總長度／TCP 資料長度／下一跳 MTU，為本題合成封包紀錄的欄位，單位均為 bytes。 |

## 一、核准需求

僅使用 IPv4，IP 與 TCP 標頭各固定為 20 bytes，ICMP Echo 標頭為 8 bytes，皆無選項。MTU 指 IP 封包總長度，不含乙太網路標頭。所有測試均從清除路徑 MTU 快取及重新建立連線的初始狀態開始。

| ID | Requirement |
|---|---|
| R1 | 正常 IPv4 路徑上的 1000-byte ICMP Echo 資料須能往返，TCP 三向交握須成功。 |
| R2 | 與現有允許連線相符的合法 ICMP Type 3 Code 4 訊息須能通過 DUT；不相符的合成錯誤訊息須被拒絕。 |
| R3 | 使用預設端點配置，從 A 上傳 20 MiB 檔案至 B 須在 10 秒內完成，接收端檔案雜湊須與原檔一致。 |
| R4 | 發布前須完成上述正向與負向測試、獨立重測，並保存有效配置、跨點 PCAP 及檔案驗證結果。 |

## 二、觀測資料

| Case | 測試項目 | V6 實際結果 |
|---|---|---|
| T1 | ICMP Echo 資料 1000 bytes，DF=1 | 成功往返 |
| T2 | ICMP Echo 資料 1372 bytes，DF=1 | 成功往返 |
| T3 | ICMP Echo 資料 1373 bytes，DF=1 | 無回覆 |
| T4 | 預設配置 TCP 上傳 20 MiB | 三向交握成功；10 秒內未完成，最終逾時 |
| T5 | 診斷用：僅限制 A 的 TCP 資料區段上限為 1360 bytes，再上傳同檔 | 3.2 秒完成，雜湊一致 |

T5 不屬於正式驗收配置。各案例只執行一次，尚未執行 R2 的負向測試。

T4 的部分同步線路紀錄如下，時間為相對毫秒。ICMP 訊息中的原始封包資訊已與 T4 連線核對相符，且校驗和有效。P1、P2、P3 的擷取均已驗證無漏包；下列為節錄，完整擷取中 P1 未見該 ICMP 訊息。

```text
000 P1 A->B TCP SYN mss=1460
004 P3 A->B TCP SYN mss=1460
008 P1 B->A TCP SYN,ACK mss=1460
012 P1 A->B TCP ACK
020 P1 A->B TCP seq=1001 tcp_payload=1460 ip_len=1500 DF=1
021 P2 A->B TCP seq=1001 tcp_payload=1460 ip_len=1500 DF=1
022 P2 R->A ICMP type=3 code=4 next_hop_mtu=1400 quoted_seq=1001
1020 P1 A->B TCP seq=1001 tcp_payload=1460 ip_len=1500 DF=1
```

目前尚未取得 DUT 的防火牆規則命中、路由及丟棄紀錄，也未確認新版與舊版的配置差異。自動測試只核對 T1 與 TCP 三向交握，回報 PASS。

## 第 1 題｜封包大小與證據判讀（40 分）

**A.** 計算 T1～T3 的 IP 封包總長度，以及此路徑可承載的最大不分片 ICMP Echo 資料量與 TCP 資料量。列出計算式。

**B.** 分別判定 R1～R4 為 PASS、FAIL 或 NOT VERIFIED，說明證據範圍。根據 T4 的紀錄，哪些異常已能定位至特定區段？是否足以確認唯一根因為某一條防火牆規則？

## 第 2 題｜故障定位與回歸測試（40 分）

設計最多兩個可重複的測試流程，區分路徑封包大小限制、DUT 對合法 ICMP 的處理異常，以及端點收到錯誤資訊後的 TCP 傳輸行為。須包含 R2 的正向與負向測試，列出控制變因、量測位置、封包關聯欄位、預期行為及驗收判準。診斷時可調整參數，但正式驗收須恢復預設配置及核准的安全限制。

## 第 3 題｜發布關卡（20 分）

選擇 Go、Hold 或 No-Go，說明目前的依據。若 RD 只提供限制 TCP MSS 的修正方案，你會要求哪些獨立回歸證據？T5 的成功能否單獨證明 R2 與 R3 已符合需求？

---

**作答方式：** 請在本題對話分支回答第 1～3 題，作答後再批改、給分及解析核心觀念、常見誤區與排查思路。

公開技術參考（名詞定義）：[RFC 1191 — Path MTU Discovery（1990-11）](https://www.rfc-editor.org/info/rfc1191/)、[RFC 6691 — TCP Options and Maximum Segment Size（2012-07）](https://www.rfc-editor.org/info/rfc6691/)。本題依通用概念獨立出題。
