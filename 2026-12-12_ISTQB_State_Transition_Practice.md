# 今日技術練習｜2026/12/12

**主題：ISTQB-CTFL × State Transition Testing × 狀態轉移覆蓋率**

**難度：★★★★☆｜10–15 分鐘｜滿分 100 分｜首輪只出題**

## 情境

你負責驗證設備維護申請系統。RD 宣稱所有狀態都曾被測試，因此狀態轉移測試已完成。以下為原創情境及合成數據。

## 名詞與縮寫速查

| 名詞 | 意義與用途 |
|---|---|
| ISTQB-CTFL (Certified Tester Foundation Level) | 國際軟體測試資格委員會基礎級認證，涵蓋測試技術與基本觀念。 |
| State Transition Testing | 狀態轉移測試，依系統狀態及事件建立測試。 |
| State / Event | 狀態／事件，用於描述系統目前情況及觸發操作。 |
| Valid Transition | 有效轉移，指規格允許的狀態轉移。 |
| Invalid Transition | 無效轉移，指規格不允許的狀態與事件組合。 |
| Coverage | 覆蓋率，已涵蓋的指定覆蓋項目占全部指定項目的比例。 |

## 一、核准需求

每個申請初始狀態為 Draft。以下為完整的有效轉移表。

| 編號 | 起始狀態 | 事件 | 目標狀態 |
|---|---|---|---|
| V1 | Draft | submit | Pending |
| V2 | Pending | approve | Approved |
| V3 | Pending | reject | Draft |
| V4 | Pending | cancel | Cancelled |
| V5 | Approved | complete | Closed |
| V6 | Draft | cancel | Cancelled |

事件全集為 submit、approve、reject、cancel、complete。表中未列出的狀態與事件組合均須拒絕，保持原狀態且不得產生業務副作用。Closed 與 Cancelled 為終止狀態。

專案發布門檻：五個狀態及六個有效轉移均須達 100% 覆蓋率，所有無效組合均須驗證拒絕行為，且不得存在未修正的需求違規。

## 二、現有測試紀錄

每個案例使用新的申請，箭頭表示實際觀測到的狀態變化。

| Case | 操作及實際結果 |
|---|---|
| T1 | Draft → submit → Pending → approve → Approved → complete → Closed |
| T2 | Draft → cancel → Cancelled |
| T3 | Draft → approve → Draft（拒絕，無副作用） |
| T4 | Draft → submit → Pending → complete → Closed（操作成功） |

T1 至 T3 符合各自預期結果。T4 的自動評測只檢查最終狀態是否為 Closed，回報 PASS。

## 第 1 題｜覆蓋率計算（35 分）

A. 計算 T1 至 T4 合計的狀態覆蓋率、有效轉移覆蓋率及無效組合嘗試覆蓋率，列出分子、分母與已涵蓋的項目。有效轉移只計入實際符合規格的轉移；無效組合嘗試覆蓋率不代表拒絕行為正確。

B. 判定 T4 是否符合需求，並說明自動評測結果能否作為合格證據。

## 第 2 題｜補充測試設計（40 分）

A. 不修改現有案例，設計最少數量的新申請測試序列，使有效轉移覆蓋率達到 100%。列出每一步的事件及預期狀態，說明最少數量的理由。

B. 列出尚未嘗試的無效狀態與事件組合，並設計其中兩個具體測試案例，包含前置條件、操作、預期狀態及副作用檢查。

## 第 3 題｜發布判斷（25 分）

選擇 Go、Hold 或 No-Go，說明依據。若 RD 修正 T4 後宣稱所有狀態均已涵蓋，請列出重新放行所需的證據，並區分覆蓋率與測試通過率。

---

**作答方式：** 請在本題對話分支回答第 1～3 題，作答後再批改及解析。
