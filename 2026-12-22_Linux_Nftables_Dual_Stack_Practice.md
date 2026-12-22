# 今日技術練習｜2026/12/22

**主題：Linux / Security × nftables × IPv4／IPv6 雙協定堆疊防火牆驗證**

難度：★★★★☆｜10–15 分鐘｜滿分 100 分｜首輪只出題

## 情境｜應用程式回覆 403，是否代表防火牆已成功阻擋？

你負責驗證 Linux 工業閘道器 V6 的管理介面。新版同時支援 IPv4 與 IPv6（Dual Stack，雙協定堆疊）。管理服務只允許維護網路連線；訪客網路不得建立管理服務的 TCP 連線。研發團隊表示訪客無法登入，所以建議發布。

本題為原創隔離 LAB，所有位址、規則、紀錄及門檻均為合成資料，不涉及實際外部設備。

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| IPv4 / IPv6 | Internet Protocol version 4 / 6；網際網路協定第四／六版，用於網路定址及封包傳送。 |
| Netfilter / nftables | Linux 核心封包處理框架／封包過濾規則系統，用於實作主機防火牆。 |
| Address Family | 位址家族；`ip`、`ip6`、`inet` 分別適用於 IPv4、IPv6、兩者。 |
| Input Hook / Base Chain | 本機輸入掛鉤／基礎鏈，用於在指定核心封包處理階段套用規則。 |
| `iifname` / `meta nfproto` / `tcp dport` | 輸入介面名稱／網路層協定家族／TCP 目的連接埠，均為規則比對條件。 |
| `ct state established,related` | Connection Tracking（連線追蹤）狀態條件，用於比對既有連線及相關流量。 |
| `counter` / `accept` / `drop` / `policy` | 封包與位元組計數／允許／丟棄／基礎鏈預設判決，用於觀測及控制封包。 |
| TCP / SYN | Transmission Control Protocol / Synchronize；傳輸控制協定／同步旗標，用於建立及維持可靠連線。 |
| HTTP 403 | Hypertext Transfer Protocol 403 Forbidden；應用層拒絕存取的回覆狀態。 |
| ICMPv6 / NDP | Internet Control Message Protocol version 6 / Neighbor Discovery Protocol；IPv6 控制訊息協定／鄰居探索協定，用於診斷及本地鏈路鄰居探索等功能。 |
| `nft list ruleset` / `nft monitor trace` | 分別列出有效規則集及觀測已啟用 nftrace 的封包追蹤事件。 |

## 一、核准需求

管理服務監聽本機 TCP 8443 的 IPv4 與 IPv6 位址。兩個網路位於不同實體介面，測試端皆已正確配置路由。使用隔離 LAB 的合成帳號及測試憑證。

| 網路 | DUT 介面 | IPv4 網段 | IPv6 網段 |
|---|---|---|---|
| 維護網路 | mgmt0 | 192.0.2.0/24 | 2001:db8:10::/64 |
| 訪客網路 | guest0 | 198.51.100.0/24 | 2001:db8:20::/64 |

DUT = Device Under Test（受測設備）。

| ID | Requirement |
|---|---|
| R1 | 維護網路的 IPv4、IPv6 均須能建立 TCP 8443 連線，使用有效測試憑證取得 HTTP 200。 |
| R2 | 訪客網路的 IPv4、IPv6 均須由主機防火牆阻止建立 TCP 8443 連線，不得依賴應用層身分驗證。 |
| R3 | 修正防火牆時須保留必要的 IPv6 鄰居探索功能；清除鄰居快取後，維護網路仍須能完成 NDP 並正常連線。 |
| R4 | 發布前須完成四種網路／協定組合各至少 10 次獨立新連線測試，以及 R3 的獨立驗證，保存規則集、封包與服務紀錄。 |

## 二、有效規則與觀測資料

下列是本 LAB 的完整有效 nftables 規則集；無其他防火牆、代理或轉址規則。管理服務在兩種協定均正常監聽。

```nft
table inet lab_filter {
    chain input {
        type filter hook input priority filter; policy drop;
        iifname "lo" accept
        ct state established,related accept
        meta l4proto ipv6-icmp accept
        iifname "mgmt0" tcp dport 8443 counter accept comment "M1"
        iifname "guest0" meta nfproto ipv4 tcp dport 8443 counter drop comment "G1"
        tcp dport 8443 counter accept comment "L1"
    }
}
```

每個案例皆使用新的 TCP 連線，沒有可重用的既有連線；每個案例只執行一次。雙方封包擷取均已確認無漏包。表中的 M1、G1、L1 為第一個 SYN 的終止規則標記，已由測試工具啟用的單封包追蹤確認，不是整條連線的計數總和。

| Case | 來源 | 協定 | 首個 SYN 終止規則 | TCP 交握 | 應用層結果 |
|---|---|---|---|---|---|
| T1 | mgmt0 | IPv4 | M1 | 成功 | HTTP 200 |
| T2 | mgmt0 | IPv6 | M1 | 成功 | HTTP 200 |
| T3 | guest0 | IPv4 | G1 | 未完成 | 無回覆 |
| T4 | guest0 | IPv6 | L1 | 成功 | HTTP 403 |

訪客案例使用無管理權限的測試帳號。T4 的服務紀錄確認 403 由管理應用程式產生。自動評測器只要求維護案例回覆 200、訪客案例未取得 200，因此四個案例均列為 PASS。尚未執行清除鄰居快取後的 NDP 驗證及獨立重測。

## 第 1 題｜規則與證據判讀（40 分）

**A.** 依規則順序，說明 T1～T4 的第一個 SYN 如何取得最終判決。列出各案例的需求預期與實際結果，計算自動評測通過率及依 R1、R2 判定的已執行案例通過率（列出分子與分母）。

**B.** 對 R1～R4 分別標記 PASS、FAIL 或 NOT VERIFIED，說明證據範圍。若只取得 T3 的連線逾時而沒有規則追蹤，能否單獨證明防火牆已正確阻擋？

## 第 2 題｜修正與回歸測試（40 分）

提出一個最小規則修正方案，使 R1、R2 能同時成立，並說明對 R3 的可能影響。再設計最多兩個可重複的驗證流程，涵蓋四種網路／協定組合及 NDP。列出初始狀態、控制變因、觀測位置、規則命中證據與驗收判準。所有變更僅限隔離 LAB，不得停用整套防火牆或 IPv6 作為正式修正。

## 第 3 題｜發布關卡（20 分）

選擇 Go、Hold 或 No-Go，說明依據。假設修正版的訪客 IPv4、IPv6 皆無法取得 HTTP 200，你仍需要哪些證據才能放行？另設計一個只修改合成測試紀錄的負向對照，驗證新版評測器能否辨識「應用層拒絕但網路層未依需求阻擋」的情況。

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再批改、給分及解析核心觀念、常見誤區與排查思路。

公開技術參考（通用概念）：[Netfilter — nftables manual](https://netfilter.org/projects/nftables/manpage.html)、[nftables wiki — Nftables families](https://wiki.nftables.org/wiki-nftables/index.php/Nftables_families)（2026-12-22 查閱，線上文件未固定版次）。本題依通用概念獨立出題。
