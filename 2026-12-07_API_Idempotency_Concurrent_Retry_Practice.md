# 今日技術練習｜2026/12/07

**主題：軟體測試／驗證策略 × API Idempotency × Concurrent Retry × 資料一致性**

**難度：★★★★☆｜預估 10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境｜兩次 API 回覆都成功，為什麼同一筆任務被執行兩次？

你負責驗證設備管理平台的診斷任務 API。客戶端在網路逾時後會重送請求，新版服務使用冪等鍵（Idempotency Key）識別重複操作。RD 認為只要重送時回傳成功及相同的 job_id，就代表冪等功能合格。

本題為原創隔離 LAB，使用模擬設備及合成任務，不連接正式設備。所有數據與驗收門檻皆為虛構的產品需求。

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| API | Application Programming Interface；應用程式介面，本題用於提交診斷任務。 |
| Idempotency / Idempotency Key | 冪等性／冪等鍵，用於描述重複操作的效果及識別同一邏輯請求。 |
| Timeout / Retry | 逾時／重試，用於描述等待回覆超過時限及重新送出請求。 |
| Concurrent Request | 並行請求，指處理時間可能互相重疊的多個請求。 |
| Race Condition | 競爭條件，指結果可能取決於多個操作的執行順序或時序。 |
| Commit / Side Effect | 交易提交／副作用，分別描述持久化資料變更及對外部系統造成的效果。 |
| HTTP 200 / 201 / 409 | Hypertext Transfer Protocol；成功／已建立資源／衝突，本題依核准 API 契約使用。 |
| `run_id` / `job_id` / `execution_id` | 測試執行、任務與實際診斷執行識別碼，用於關聯各量測點。 |
| Test Oracle / Negative Control | 測試判準依據／負向對照，用於判定結果及檢驗驗證機制。 |

## 一、已核准需求

API 為 `POST /lab/jobs`。冪等鍵在同一帳號下有效 24 小時。本題所有請求都在有效期內；payload 為診斷目標及診斷類型，沒有其他可變欄位。

| ID | Requirement |
|---|---|
| REQ-01 | 首次有效請求須建立一筆任務並回傳 HTTP 201；同帳號、同鍵、同 payload 的重送須回傳 HTTP 200 及原 job_id，不得新增任務或再次執行診斷。 |
| REQ-02 | REQ-01 同樣適用於回覆遺失後的重試及同時抵達的重複請求；對每一組同鍵同 payload 的首次並行請求，恰有一筆回傳 201，其餘回傳 200。 |
| REQ-03 | 同帳號、同鍵但不同 payload，且原任務已建立時，須回傳 HTTP 409，不得改寫原任務或產生新的診斷執行。不同帳號可各自使用相同鍵。 |
| REQ-04 | 發布前須完成循序重送、回覆遺失、並行重送、payload 衝突與跨帳號隔離的測試，保存獨立持久化資料及實際診斷執行證據，並完成重測。 |

## 二、觀測結果

候選版本 V7。每個案例使用獨立初始環境，無其他任務來源。測試於工作佇列清空、所有診斷完成後收尾；資料庫及模擬設備紀錄由獨立工具取得。各案例的鍵皆為 K1，除 T5 外均使用帳號 A；相同 payload 記為 P1，不同 payload 記為 P2。

| Case | 請求條件 | 客戶端回覆（依請求列出） | 持久化任務數 | 實際診斷執行數 |
|---|---|---|---:|---:|
| T1 | P1 循序送出兩次 | 201/J1、200/J1 | 1 | 1 |
| T2 | P1 首次回覆遺失，逾時後重送 | Timeout、200/J2 | 1 | 1 |
| T3 | P1 兩個請求並行抵達 | 201/J3、200/J3 | 1 | 2 |
| T4 | P1 完成後，以同鍵送 P2 | 201/J4、409 | 1 | 1 |
| T5 | 帳號 A、B 各送 P1 一次 | 201/J5、201/J6 | 2 | 2 |

T2 首次請求的服務端紀錄顯示已提交任務並產生 201 回覆，但測試網路未將回覆交付客戶端。T4 原任務 payload 核對為 P1；T5 的兩筆任務帳號、payload 及實際執行均已核對正確。其餘案例的任務 payload 均為 P1。

T3 的跨來源紀錄節錄如下，時間使用同一測試時鐘：

```text
run_id=IDEM-1207-T3
00.000 ingress request=R1 account=A key=K1 payload=P1
00.001 ingress request=R2 account=A key=K1 payload=P1
00.015 database commit job_id=J3
00.020 api response request=R1 status=201 job_id=J3
00.021 api response request=R2 status=200 job_id=J3
00.100 simulator execution_id=E81 job_id=J3 completed=true
00.150 simulator execution_id=E82 job_id=J3 completed=true
```

E81、E82 為模擬設備分別完成的兩次實際診斷，不是同一事件的重複日誌。尚未取得完整工作佇列投遞、消費者處理及交易紀錄；五個案例各只執行一次。CI（Continuous Integration，持續整合）只核對回覆狀態及 job_id，結果為 5/5 PASS。

## 第 1 題｜需求與證據判讀（35 分）

**A.** 分別判定 T1～T5 的功能結果，並對 REQ-01～REQ-04 標記 PASS、FAIL 或 NOT VERIFIED，說明結論適用範圍。

**B.** T2 的 Timeout 能否證明首次請求未執行？T3 的相同 job_id、單一持久化任務及兩筆 execution_id 各能證明什麼？目前是否足以確認唯一根因為 API 層的 Race Condition？

## 第 2 題｜驗證設計與故障定位（40 分）

設計最多兩個可重複的測試流程，可在每個流程內執行多組參數。須涵蓋五種需求情境，並能區分 API 任務建立、佇列投遞及工作消費者執行等階段的異常。可控制請求同步起點、回覆遺失及重試時機，並取得獨立資料庫、佇列與模擬設備紀錄；不得降低驗收要求或使用正式設備。

```text
Test Flow ID:
Initial State / Version / Test Parameters:
Trigger and Execution Steps:
Observation Points / Event Correlation:
Independent Oracle / PASS / FAIL Criteria:
Repetition / Reset / Evidence to Preserve:
```

## 第 3 題｜發布關卡與負向對照（25 分）

**A.** 依目前證據選擇 Go、Hold 或 No-Go，區分需求違規、未完成的驗證及未確認的根因。

**B.** 假設修正後 CI 仍為 5/5 PASS，提出重新放行所需的獨立回歸證據。另設計一個僅使用合成紀錄副本的負向對照，確認驗證機制能辨識 API 回覆與資料庫任務數均合格，但外部診斷被重複執行的情況。

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再逐項批改、給分，並解析核心觀念、常見誤區與排查思路。
