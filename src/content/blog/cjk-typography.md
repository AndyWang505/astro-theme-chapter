---
title: '中英混排的技術文章怎麼寫'
description: '中文技術文章幾乎一定會混到英文和程式碼。這篇整理標點、空格、術語和程式碼的處理方式，也順便展示 Chapter 的中文排版。'
pubDate: 'August 30 2026'
tags: ['CJK', 'Typography', 'Writing']
category: 'Notes'
---

中文技術文章很難只寫中文：套件叫 `astro-expressive-code`，錯誤訊息是 `TypeError: Cannot read properties of undefined`，指令是 `pnpm build`。這篇整理中英混排時常見的問題，也是 Chapter 中文排版的示範頁。介面維持英文，文章內容用中文，兩者可以並存。

## 中文和英文之間要不要空格

中文和英文、數字之間加一個半形空格，讀起來比較不擠：

- 推薦：在 React 18 之後，Suspense 可以搭配 SSR 使用。
- 不推薦：在React 18之後，Suspense可以搭配SSR使用。

全形標點前後不用加空格，因為標點本身已經留了空間：「這是 TypeScript 的寫法。」而不是「這是 TypeScript 的寫法 。」

### 數字和單位

數字和單位之間加空格，例如 `16 GB`、`200 ms`；百分比和度數例外，寫成 `40%`、`90°`。

## 標點用全形

中文句子裡的標點用全形：，。、；：「」（）。英文句子或程式碼裡保留半形。

引號用「」和『』，比 “” 更不容易和英文引號混在一起：

> 他說：「這個 API 回傳的是『已發布』的文章，不包含草稿。」

## 術語：保留原文還是翻譯

原則是讀者會在哪裡看到這個詞：

| 情況 | 做法 | 例子 |
| --- | --- | --- |
| 指令、API、設定名稱 | 保留原文，用行內程式碼 | `getStaticPaths`、`timeZone` |
| 業界通用、沒有好翻譯 | 保留原文 | middleware、hydration |
| 已有通行譯名 | 用中文 | 快取、非同步、相依套件 |
| 第一次出現的冷門詞 | 中文加原文 | 內容層（content layer） |

同一篇文章裡，同一個概念只用一種寫法。前面寫「快取」，後面就不要改寫成 cache。

## 程式碼和註解

程式碼區塊裡的註解可以寫中文，等寬字型會讓中文和英文各自對齊：

```ts title="src/lib/reading-time.ts"
// 中文以字計算，英文以單字計算
export function countWords(text: string): number {
  const cjk = text.match(/[一-鿿]/g)?.length ?? 0; // 中文字數
  const latin = text.replace(/[一-鿿]/g, ' ').split(/\s+/).filter(Boolean).length;
  return cjk + latin;
}
```

變數和函式名稱還是用英文。中文變數名稱在大多數語言裡合法，但會讓搜尋和協作都變麻煩。

## 這個主題怎麼處理中文

Chapter 在排版上為中文做了幾件事：

1. **字型**：macOS 和 iOS 用系統的蘋方；其他平台載入 Noto Sans TC，字型檔依 Unicode 範圍切分，頁面只下載用到的字。
2. **行高**：內文行高比一般英文主題高，中文方塊字排在一起才不會擠。
3. **閱讀時間**：中文以字計算，不會因為沒有空格就被算成一個超長單字。
4. **網址**：中文的分類和標籤可以直接當網址，例如 `/archive/tag/心得/`。

## 小結

中英混排沒有唯一正確的規則，重要的是同一個網站維持一致。挑一套規則寫進專案的寫作指南，比每篇文章各自判斷省事得多。
