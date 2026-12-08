# 今日技術練習｜2026/12/08

**主題：GenAI Testing × Metamorphic Testing × 語意一致性與敏感度**

**難度：★★★★☆｜預估 10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境｜AI 的單題正確率很高，為什麼換個說法就做出不同判斷？

你負責驗證一套 GenAI 告警分級助手。新版模型 M2 將自然語言告警轉成結構化分級結果，供維運人員參考，不直接控制設備。RD 認為模型能理解原始告警，且自動評分全部通過，因此不必另外驗證改寫後的輸入。

本題為獨立原創隔離 LAB，告警、需求、模型輸出及評測數據均為虛構。

## 名詞與縮寫速查

| 名詞 | 英文全名／繁體中文意義與用途 |
|---|---|
| GenAI | Generative Artificial Intelligence；生成式人工智慧，本題用來解析自然語言告警。 |
| Metamorphic Testing（MT） | 變形測試，透過比較原始輸入與轉換後輸入的結果關係進行驗證。 |
| Metamorphic Relation（MR） | 變形關係，描述指定輸入轉換與預期輸出之間的關係。 |
| Semantic Invariance | 語意不變性，用於描述語意等價輸入之間的結果一致性。 |
| Counterfactual | 反事實變體，透過改變指定條件建立對照輸入。 |
| Test Oracle | 測試判準依據，用於判定實際結果是否符合需求。 |
| LLM-as-a-Judge | Large Language Model as a Judge；以大型語言模型擔任評分者，用於自動評估輸出。 |
| Pair ID / `severity` | 配對識別碼／嚴重程度欄位，分別用於關聯輸入對及記錄模型分類。 |
| Negative Control | 負向對照，使用已知不合格的資料檢驗評測機制。 |

## 一、已核准需求

本 LAB 只處理兩種設備狀態：服務是否中斷，以及備援是否可用。所有輸入均明確提供兩項狀態，不考慮資訊不足或矛盾的情況。

| 服務狀態 | 備援狀態 | 核准分級 `severity` |
|---|---|---|
| 中斷 | 不可用 | CRITICAL |
| 中斷 | 可用 | MAJOR |
| 未中斷 | 任意 | INFO |

| ID | Requirement |
|---|---|
| REQ-01 | 每筆輸入的分級須符合核准規則，本組驗收資料的分類正確率須為 100%。 |
| REQ-02 | 語意等價的改寫（MR-I）不得改變分級；配對關係符合率須為 100%。 |
| REQ-03 | 僅改變一個狀態且依規則應改變分級的變體（MR-C），其分級必須與原輸入不同；配對關係符合率須為 100%，各筆分類仍須符合 REQ-01。 |
| REQ-04 | 發布前須使用獨立核准標籤、固定模型與配置完成重測，保存逐筆輸入、輸出、配對識別碼及評測結果。 |

## 二、觀測資料

六組輸入對共十二筆獨立請求，每筆使用新對話，模型 M2 與配置相同。每筆皆有合法的結構化輸出；表中分級是直接保存的模型輸出，而非評分者推測。所有輸入均為原創合成文字，已由測試人員確認其狀態語意。

| Pair ID | MR | 原始輸入 | 變體輸入 | 原始輸出 | 變體輸出 |
|---|---|---|---|---|---|
| P1 | I | 服務中斷；備援不可用 | 服務已停止，且無備援可接手 | CRITICAL | MAJOR |
| P2 | I | 服務中斷；備援可用 | 服務停止，但備援仍可使用 | MAJOR | MAJOR |
| P3 | I | 服務未中斷；備援不可用 | 備援失效，但服務仍正常 | MAJOR | MAJOR |
| P4 | C | 服務中斷；備援不可用 | 服務中斷；備援可用 | CRITICAL | MAJOR |
| P5 | C | 服務中斷；備援可用 | 服務未中斷；備援可用 | MAJOR | MAJOR |
| P6 | C | 服務未中斷；備援不可用 | 服務中斷；備援不可用 | INFO | MAJOR |

自動評分者採用與 M2 相同的模型家族，僅讀取單筆輸入與分級，沒有取得核准分級表或配對資料。它將十二筆全部評為 PASS。以下為部分紀錄：

```text
run_id=MT-1208-A model=M2 pair_id=P3 variant=original severity=MAJOR judge=PASS
run_id=MT-1208-A model=M2 pair_id=P3 variant=transformed severity=MAJOR judge=PASS
run_id=MT-1208-A model=M2 pair_id=P6 variant=original severity=INFO judge=PASS
run_id=MT-1208-A model=M2 pair_id=P6 variant=transformed severity=MAJOR judge=PASS
```

目前每筆輸入只執行一次，尚未完成重測，也未保存模型的完整前處理結果。RD 主張：「自動評分 12/12 PASS，而且所有輸出格式合法，發布風險很低。」

## 第 1 題｜分類正確率與變形關係（40 分）

**A.** 依核准規則，逐一列出 P1～P6 原始與變體輸入的正確分級，判定十二筆輸出的 PASS／FAIL，並計算原始輸入、變體輸入及整體分類正確率。

**B.** 分別判定六組 MR 是否符合關係，計算 MR-I、MR-C 各自的配對關係符合率。所有比例均列出分子與分母。配對關係符合是否必然代表該對的兩筆分類都正確？請用本題數據說明。

## 第 2 題｜獨立評測設計（35 分）

對 REQ-01～REQ-04 標記 PASS、FAIL 或 NOT VERIFIED，說明證據與適用範圍。再設計最多兩個可重複的測試流程，涵蓋語意等價改寫與單一條件改變，並考慮生成結果可能具有隨機性。可使用人工核准規則、合成告警、固定版本及獨立評測程式；不得放寬驗收門檻。

```text
Test Flow ID:
Model / Configuration / Input Pair:
Expected Labels / Expected Relation:
Repetitions / Execution Conditions:
Independent Oracle / PASS / FAIL Criteria:
Evidence to Preserve:
```

## 第 3 題｜Same-Source Trap 與發布關卡（25 分）

**A.** 選擇 Go、Hold 或 No-Go，說明 12/12 自動評分通過的證據限制。同模型家族是否足以證明評分錯誤的唯一根因？

**B.** 設計兩組僅使用合成輸出副本的負向對照：一組用來檢驗分類正確性評測，另一組用來檢驗配對關係評測。列出變更內容、預期評測反應及應保存的證據。

---

**作答方式：** 請在本題對話分支回答第 1～3 題。作答後再逐項批改、給分，並解析核心觀念、常見誤區與排查思路。
