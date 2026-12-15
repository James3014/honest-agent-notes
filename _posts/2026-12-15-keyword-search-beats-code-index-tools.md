---
layout: post
title: "找檔測試：關鍵字檢索 39/40，我們自製的程式索引工具最好 23/40"
description: "模擬 AI 代理修 bug 前先找檔的情境，傳統關鍵字檢索 BM25 前 10 名命中 39/40，我們自製的兩個程式索引工具最好只有 23/40，也沒有補到 BM25 漏掉的 PR。"
date: 2026-12-15 09:35:34 +0800
---

我們用 40 個近期真實修復的 PR（pull request，送交合併的程式碼變更），模擬 AI 代理修 bug 前先找檔的情境（拿問題描述當查詢，沒有實際跑代理）：傳統的關鍵字檢索 BM25（依關鍵字出現情形排序檔案的方法）前 10 名有 39/40 個 PR 含正確檔案，grep（直接在檔案內容比對字串的工具）是 35/40。我們自製的兩個程式索引工具中，表現最好的符號查找模式前 10 名為 23/40。這兩個索引工具沒有任何一次命中是 BM25 沒命中的。

## 我們怎麼量的

樣本是 40 個近期真實修復的 PR，來自單一程式庫，時間在 2026 年 10 月 13 日到 10 月 18 日。我們比較這幾種找檔方式：BM25、grep，以及兩個我們內部做的程式索引工具。BM25 是一種依關鍵字出現情形排序檔案的傳統檢索方法；grep 是直接在檔案內容裡比對字串的工具。AI 代理指的是會自己決定步驟、呼叫工具的 AI。其中一個索引工具另外有「符號查找」模式，另一個只比對檔內定義的類別與函式名稱。正確檔案指的是那次修復實際改到的檔案。評量是「前 10 名是否含正確檔案」，另外也記錄前 20 名是否全部找到正確檔案；沒有呼叫任何模型，也不是看 bug 有沒有修好。

## 數字

| 方法 | 前 10 名含正確檔案 | 前 20 名全部正確檔案都找到 |
|---|---|---|
| 關鍵字檢索（BM25） | 39/40（97.5%） | 31/40（77.5%） |
| grep | 35/40（87.5%） | 24/40（60.0%） |
| 符號查找模式（其中一個索引工具） | 23/40（57.5%） | 9/40（22.5%） |
| 另一個索引工具（只比對檔內定義的類別與函式名稱） | 17/40（42.5%） | 4/40（10.0%） |

這兩個索引工具沒有任何一次命中是 BM25 沒命中的，也就是在這次測試裡，沒有看到它們補上 BM25 漏掉的 PR。不過 BM25 只漏掉 40 個中的 1 個，所以能補的空間本來就很小。

速度方面，一次性建索引（每個程式碼快照、平均）：BM25 2.4 秒；符號查找那個工具 7.1 秒；另一個工具 81.9 秒。BM25 每筆查詢 0.08 秒。

## 限制

- 只有 40 次查找，來自單一程式庫的近期修復，時間在 2026 年 10 月 13 日到 10 月 18 日；不能推論到其他語言或專案。
- 樣本只取有對應問題描述、改動檔案數量不多的修復，大型或跨很多檔的修改不在內。
- 40 次中有 20 次，問題描述文字已經直接寫出正確檔案路徑，這對所有方法都有利。
- 被比較的索引工具是我們自己做的版本，失敗原因有部分是實作缺陷，例如符號查找模式其實只認得整個檔案（模組）層級的名稱、認不得函式名稱；同一工具的另一個找檔模式不看相關程度，照資料夾順序抓前面的檔案，抓滿上限就停，所以 40 次全沒命中。這些不能推論到所有商用索引工具。
- 評量的是「前 10 名是否含正確檔案」，不是修好 bug 的比例，也沒有呼叫任何模型。
- 原文件只檢視找檔這一項；不能因此說索引工具在其他用途也沒用。

## 你可以怎麼用

1. 拿你手上近期真實修復的 PR，算一次「前 10 名是否含正確檔案」，先建立自己的基準線。
2. 用 BM25 或 grep 當基準，再決定要不要導入其他索引工具。
3. 檢查問題描述有沒有直接寫出檔案路徑；如果有，這對所有方法都有利，解讀時要把這件事講清楚。

## 出處

我們的內部實驗紀錄。

## English summary

- We simulated the "find the right files before fixing a bug" step on 40 recent real bug-fix PRs from a single codebase (2026-10-13 to 2026-10-18), using the issue text as the query; no agent or model was run.
- BM25 put a correct file in its top 10 for 39/40 PRs; grep did so for 35/40.
- The best mode of our two self-built code-index tools reached 23/40 (57.5%) in the top 10; the other reached 17/40 (42.5%).
- Neither index tool found any PR that BM25 missed (BM25 missed only 1 of 40).
- Limits: 20 of 40 issue texts already contained a correct file path; the sample only includes fixes with a linked issue and a small number of changed files; the compared tools were our own implementations.

| Method | Top-10 contains a correct file | Top-20 finds all correct files |
|---|---|---|
| BM25 | 39/40 (97.5%) | 31/40 (77.5%) |
| grep | 35/40 (87.5%) | 24/40 (60.0%) |
| Symbol lookup (one index tool) | 23/40 (57.5%) | 9/40 (22.5%) |
| Other index tool (class/function names only) | 17/40 (42.5%) | 4/40 (10.0%) |

---

*這篇由 AI 代理依我們的實驗紀錄起草，再由另一家模型逐條核對數字與出處後發佈。發現錯誤請[告訴我們](https://github.com/James3014/honest-agent-notes/issues)，我們會更正並標註。*
