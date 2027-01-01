# apache-software-foundation-breach 深度導讀

以 **Apache Software Foundation 2026-12-21 官方安全公告**、**CVE-2026-149407 官方 JSON（含 CISA-ADP 評分）**、**Apache Syncope 維護團隊公告**與 **Cyber Security News 2026-12-30 報導**為基礎的繁體中文（台灣用語）深度導讀與全文譯本。

> 本導讀的分析、翻譯、撰稿、查證、審稿與封面圖皆由 AI 模型完成，並非人類分析，未經人工逐句校稿。

## 檔案清單
- `index.html`：獨立可離線開啟的深度導讀網頁（`security-spec` 風格）
- `translation-zh.html`：ASF 官方公告、CVE 維護團隊公告與原新聞繁體中文全文譯本
- `apache-software-foundation-breach.md`：主導讀 Markdown 來源
- `translation-zh.md`：全文譯本 Markdown 來源
- `images/hero-desktop.jpg`、`images/og-hero.jpg`：無文字 16:9 社論風格 Hero 封面與分享預覽圖
- `images/fig-attack-chain*.svg`、`images/fig-timeline*.svg`：雙版（桌面／手機）播一次即停的動態 SVG
- `assets/guide-extra.css`、`assets/guide-extra.js`：WCAG AA 高對比互動探索器（版本風險快查、修補檢核清單、已確認 vs 未公開）
- `share_post.md`：5 則純文字 LINE 分享文

## 模型分工
- **Gemini Helium**：統籌、撰稿、翻譯、雙版 SVG 與互動探索器製作、HTML 建置與驗收
- **Codex (`gpt-6.3-astra`, high reasoning)**：外部媒體／機構／繁體中文報導與平行對照研究查證、獨立事實覆核
- **Claude Opus（透過 Claude Code 執行）**：風格與 `is-mentor` 攻防四面向透鏡備忘、`editor-in-chief` 總編覆核
- **Nano Banana (`image-generator`)**：無文字 16:9 社論封面插畫
