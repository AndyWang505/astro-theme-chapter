# Chapter

[English](./README.md) | **繁體中文**

給開發者寫技術長文與系列文的 Astro 主題，三欄版面，中英文排版都顧好。

![Chapter 的桌面版與手機版：文章標題帶章節編號，旁邊是章節目錄與閱讀進度，分別為亮色與 Tokyo Night 暗色](./.github/assets/preview.webp)

## 為什麼選 Chapter

技術文章比較像一本小書，而不是動態消息。讀者會先看大綱、跳到需要的段落，之後再回來查某個細節。Chapter 照這個習慣設計：

- **標題就是大綱。** 每個 `##` 標題都是一個有編號的章節，右側目錄用同樣的編號，捲動時一直跟著你。
- **需要的東西都在手邊。** 左邊是分類和標籤，中間是文章，右邊是章節，像文件網站一樣。
- **安靜、內容優先。** 亮色是中性灰加一個強調色，暗色用 Tokyo Night，程式碼區塊在兩種模式下都和頁面一致。
- **中文和日文也好讀。** 行高、字型、閱讀時間和網址都針對 CJK 文字調整過，不只照顧英文。

## 設計

Chapter 原本是我個人部落格 [andywangtw.dev](https://andywangtw.dev) 的設計，整理成主題讓大家都能使用。

**版面**

- 1440px 以上是三欄：左欄是作者、分類和標籤（280px），中間是內容，右欄在文章頁是章節目錄，在列表頁是隨機文章、歸檔和 RSS（320px）。小於 1440px 時，列表頁把右欄移到內容下方，文章頁則隱藏左欄，讓章節目錄留在內文旁邊。小於 1024px 時左欄收進選單並顯示可橫向捲動的分類列，章節目錄收成 header 下方的一條列。
- 左右欄貼齊螢幕邊緣，用細線和中間分開，不用卡片。
- 文章內文寬度上限 720px（1920px 以上的螢幕是 880px），中文和英文的每行長度都適中。
- 文章列表依中間欄的寬度切換成一欄、兩欄或三欄，用的是 container query，不是螢幕寬度。

**風格**

- **亮色**：Apple 風格的中性灰（白底與 `#f5f5f7`，文字 `#1d1d1f`），只有一個藍色強調色（`#0066cc`）。
- **暗色**：Tokyo Night 色票（底色 `#1a1b26`、文字 `#c0caf5`、強調色 `#7aa2f7`），和程式碼區塊同一套配色，程式碼和內文看起來是同一個頁面。
- **以字為主**：大而緊的標題，章節編號（`01`、`02`）是主要的裝飾，用細線分隔，不用卡片和陰影。內文行高 1.9，適合中文閱讀。
- **毛玻璃只用在導覽**：固定的 header 和手機版的導覽列是半透明的，內容區塊都是實色。

這些都寫成 `src/styles/tokens/` 裡的設計 token，改一個地方就能調整（見[調整設計](#調整設計)）。

## 功能

- 有編號的章節，加上會跟著捲動的目錄：目前章節高亮、閱讀進度、`3 / 6` 計數
- 系列文：用 tag 把文章串成系列，每篇文章都會列出同系列的所有篇，首頁最新一篇旁邊也會列出
- 三欄版面，螢幕變窄時依序收成兩欄、一欄
- CJK 排版：自帶依 Unicode 範圍切分的 Noto Sans TC、中文以字計算閱讀時間、中文分類與標籤可直接當網址
- 程式碼區塊使用 [Expressive Code](https://expressive-code.com/)：github-light／Tokyo Night 配色、檔名標題、終端機框、行號、標記行、diff、可折疊區段
- 數學式在 build 時用 MathJax 轉成 SVG
- 歸檔頁有年度主題圖表和時間軸
- <kbd>⌘</kbd>／<kbd>Ctrl</kbd> + <kbd>K</kbd> 搜尋
- 亮暗色切換，[swup](https://swup.js.org/) 換頁動畫
- 草稿、RSS、sitemap、文章的 Open Graph 與 JSON-LD
- 介面文字集中在一個檔案，方便翻譯
- 不連到任何第三方字型或分析服務

| 首頁 | 歸檔 | 暗色模式 |
| --- | --- | --- |
| ![首頁](./.github/assets/home.webp) | ![歸檔頁](./.github/assets/archive.webp) | ![暗色模式的文章頁](./.github/assets/post-dark.webp) |

## 快速開始

需要 [Node.js](https://nodejs.org/) 22.23.4 以上。

```sh
# pnpm（建議）
pnpm create astro@latest --template AndyWang505/astro-theme-chapter

# npm
npm create astro@latest -- --template AndyWang505/astro-theme-chapter
```

也可以在 GitHub 按 **Use this template** 建立自己的 repo。

接著啟動開發伺服器：

```sh
cd my-blog
pnpm install
pnpm dev
```

主題使用 pnpm 12（寫在 `packageManager`）。有 Corepack 的話，執行一次 `corepack enable`，之後會自動用對的版本。

## 改成你自己的

需要改的東西都在 `src/config/` 和 `src/content/`：

| 檔案 | 管什麼 |
| --- | --- |
| `src/config/site.ts` | 網站名稱、網址、時區、作者資訊與連結、footer、分類、標籤、系列 |
| `src/config/banner.ts` | 首頁 banner 圖片與來源標註（沒設定時顯示格線圖案） |
| `src/config/ui.ts` | 所有介面文字、頁面語言、日期格式 |
| `src/config/pagination.ts` | 每頁文章數 |
| `src/content/blog/` | 你的文章 |
| `src/content/about.md` | 關於頁的內文 |
| `public/` | 頭像、favicon、預設分享圖 |

部署前記得把 `site.ts` 的 `url` 改成你的網域：sitemap、RSS、canonical 連結和 `robots.txt` 都靠它產生。

### 改成中文介面

介面預設是英文。打開 `src/config/ui.ts`，把 `UI` 裡的字串翻成中文，並把 `LOCALE` 改成：

```ts
export const LOCALE = {
  lang: 'zh-Hant',
  ogLocale: 'zh_TW',
  dates: 'zh-TW',
} as const;
```

日期會跟著變成「2026年11月1日」。

示範文章同時也是使用說明：[Configuring Chapter](./src/content/blog/configuring-chapter.md) 逐一說明每個設定，[Writing Long-Form Posts with Chapters](./src/content/blog/writing-long-form-posts.md) 說明章節、系列和草稿，[用中文寫部落格](./src/content/blog/chinese-interface.md) 說明怎麼把介面改成中文，本身也是中文排版的範例。準備好之後刪掉即可。

## 寫文章

文章是 `src/content/blog/` 底下的 Markdown 檔，檔名就是網址：`hello-world.md` 會在 `/post/hello-world/`。

```md
---
title: 'Hello, world'
description: '顯示在列表、搜尋和連結預覽。'
pubDate: 'December 1 2026'
heroImage: '/covers/hello.webp'
tags: ['Writing']
category: 'Notes'
---

## 第一章
```

| 欄位 | 必填 | 說明 |
| --- | --- | --- |
| `title` | 是 | |
| `description` | 是 | |
| `pubDate` | 是 | `Date` 能解析的格式都可以 |
| `updatedDate` | 否 | 和 `pubDate` 不同時顯示在日期旁 |
| `heroImage` | 否 | `public/` 底下的路徑 |
| `category` | 是 | `ARCHIVE_THEMES` 裡的其中一個分類 |
| `tags` | 是 | `ALLOWED_TAGS` 裡的 1～3 個標籤 |
| `isDraft` | 否 | 設成 `true` 只會在 `pnpm dev` 出現 |

- **章節**：`##` 是有編號的章節，`###` 會列在章節底下。
- **系列**：在 `site.ts` 的 `SITE_SERIES` 加一個 tag，同系列的文章都掛上這個 tag。
- **分類與標籤**要先列在 `site.ts`。遇到沒列的，`pnpm test` 會失敗，避免打錯字多出一次性的標籤。

## 指令

| 指令 | 作用 |
| --- | --- |
| `pnpm dev` | 在 `localhost:4321` 啟動開發伺服器 |
| `pnpm build` | 型別檢查並把網站輸出到 `dist/` |
| `pnpm preview` | 在本機預覽 build 結果 |
| `pnpm test` | 執行測試（文章分類標籤、設計 token、樣式規則） |

## 部署

`pnpm build` 會在 `dist/` 產生靜態網站，任何靜態主機都可以放。用 Vercel、Netlify 或 Cloudflare Pages 的話，連結 repo 並設定：

- Build command：`pnpm build`
- Output directory：`dist`
- Node.js 版本：22.23.4 以上

## 調整設計

顏色、間距、字級、圓角都是 `src/styles/tokens/` 裡的 CSS 變數，分三層：原始色板、語意 token（亮色與暗色）、元件尺寸。改一個地方，例如強調色或某個暗色，所有元件都會跟著變。元件只用語意 token，測試會檢查三層之間保持一致。

## 更新主題

你的部落格是主題的一份複製，主題更新不會自動套用。要合併新版本：

```sh
git remote add theme https://github.com/AndyWang505/astro-theme-chapter.git
git fetch theme
git merge theme/main --allow-unrelated-histories
```

衝突通常會出現在 `src/config/` 和 `src/content/`，也就是你改過的地方。各版本的更新內容在 [releases 頁面](https://github.com/AndyWang505/astro-theme-chapter/releases)。

## 致謝

使用 [Astro](https://astro.build/)、[Tailwind CSS](https://tailwindcss.com/)、[Expressive Code](https://expressive-code.com/)、[swup](https://swup.js.org/)、[MathJax](https://www.mathjax.org/)、[PhotoSwipe](https://photoswipe.com/)。字型：[Noto Sans TC](https://fonts.google.com/noto/specimen/Noto+Sans+TC) 與 [JetBrains Mono](https://www.jetbrains.com/lp/mono/)，皆為 SIL Open Font License，透過 [Fontsource](https://fontsource.org/) 提供。

## 授權

[MIT](./LICENSE)
