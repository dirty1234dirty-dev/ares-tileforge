<p align="center">
  <img src="assets/banner.jpg" alt="Ares Tileforge — Mousai Atelier 02" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-ares--tileforge-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-FB923C?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/ares-tileforge?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# 遊戲鍛造廠 · Ares Tileforge

> Mousai Atelier（繆思工坊）系列第 02 個專案 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge) 製作。


把「想做一個遊戲」變成「今天就能玩到的一個切片」，並用證據決定下一步。

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 製作與維護；Agent 要穩定跑起來，還需要一個可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge) 是 OLITHM 自營的 **統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；穩定分組可用率 99%+，上游真出錯才自動切換，模型絕不降級，按量計費、逐條可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="模型廣場" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="API 文檔" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客戶端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 這是什麼

Ares Tileforge 是一個可自動觸發的 Agent Skill，處理 2D 遊戲從企劃到可玩原型的完整鏈路。它用工作室式的階段與驗收紀律，避免「功能寫完但沒人玩過」的常見結局：

- 判定階段（探索、概念、原型、垂直切片、量產、Alpha、Beta、上市、營運），只做當前階段該做的事。
- 定義最小可玩證明、非目標與驗收證據，寫進 `STUDIO_HANDOFF.md`。
- 給出 2D 技術規格：固定邏輯解析度、整數縮放、固定時間步長、精靈幀表、圖層與視差。
- 用證據驗收手感、難度、效能、無障礙與存檔相容，而不是憑感覺。
- 同一個 bug 修三次仍失敗時，啟動除錯停損與 `DEBUG_HANDOFF.md`。

**適合誰**：正在做 2D 遊戲、需要可玩原型或垂直切片的人；被精靈圖、tilemap、手感與存檔問題卡住的人；想用工作室紀律整理企劃與驗收的人。

**不適合誰**：要做 3D 或 DCC 資產的人；只想寫遊戲世界觀小說的人；要剪遊戲預告片的人。這些需求會超出本技能的邊界。

## 30 秒安裝

每個專案都是獨立資料夾。安裝時把資料夾複製到 Agent 的 skills 目錄，並將名稱改為技能名 `ares-tileforge`。

```bash
# 取得專案
git clone https://github.com/dirty1234dirty-dev/ares-tileforge.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R ares-tileforge ~/.claude/skills/ares-tileforge

# Codex
mkdir -p ~/.codex/skills
cp -R ares-tileforge ~/.codex/skills/ares-tileforge

# OpenCode（放在專案內）
mkdir -p .opencode/skills
cp -R ares-tileforge .opencode/skills/ares-tileforge
```

其他支援 Agent Skills 的客戶端，把同一個資料夾放進它的 skills 目錄即可，實際路徑以該客戶端官方文件為準。安裝後開新會話，直接描述你的遊戲需求。

不需要安裝任何套件。技能不依賴特定引擎；有 Godot 或 Phaser 專案時會沿用專案既有模式，沒有時會用單檔 Canvas 切片驗證玩法。

## 快速開始

以下是可直接照抄的說法：

- 做一個 2D 像素風橫向捲軸遊戲，先給我可玩原型
- 幫我設計這個遊戲的關卡和數值平衡
- 給這個垂直切片做一次工作室級品質審查

第一句會先問平台與操作，再給最小可玩證明與單檔切片；第二句會先定節奏曲線與失敗成本，再給數值表；第三句會列出可重跑的證據，而不是風格喜好。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Ares Tileforge 15 秒自動播放演示" width="100%"></a>
</p>

900×506、20 fps 的 WebP 會自動循環播放；[點擊開啟有聲 MP4](assets/demo.mp4)（1280×720，附原創環境音）。

畫面為以生成式工具製作的原創示意，用來說明工作流與交付型態；影片由主視覺的慢速運鏡、功能字幕與進度條構成，不是實際軟體介面，也不含第三方商標圖像或素材。

## 自動觸發怎麼運作

Agent 只讀 `SKILL.md` 的 `name` 與 `description`。本技能的描述包含：

1. 能力：從企劃到 2D 可玩原型、垂直切片、精靈圖與 tilemap 規格、關卡與數值、存檔與閃退排查。
2. 英文意圖：`Use when the user asks for a 2D game prototype, pixel-art sprite ...`。
3. 觸發詞：遊戲、2D、像素風、精靈圖、sprite、tilemap、關卡、數值平衡、godot、phaser、可玩原型、遊戲企劃、垂直切片、存檔、閃退、遊戲手感、vertical slice。

要調整觸發範圍，只改 `description`。如果常被 3D 或純美術需求誤觸發，把「不適用」的邊界寫得更明確，或移除過於通用的詞。

## 工作流

| 階段 | 做什麼 | 完成條件 |
|---|---|---|
| 1 判定階段 | 認出探索到營運的哪一段 | 寫出階段、下一個 gate、要回答的問題 |
| 2 盤點 | 讀交接檔、跑起來、找既有模式 | 能說出入口、資料流與可玩範圍 |
| 3 定義 | 玩家成果、最小證明、非目標、證據 | 四項寫進交接檔 |
| 4 實作 | 只做一個安全切片，沿用專案模式 | 切片從頭玩到尾，可失敗可重來 |
| 5 證據 | 測試、實玩、截圖、效能數據 | 每項驗收都有可重跑證據 |
| 6 審查 | 對照品質門檻，缺口分類 | 阻擋項有重現步驟與停損條件 |
| 7 交接 | 更新 `STUDIO_HANDOFF.md` / `DEBUG_HANDOFF.md` | 下一個人只讀檔就能接手 |

## 目錄結構

```text
ares-tileforge/
├── SKILL.md                      # 自動觸發入口與七階段工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在讀的這一頁
├── README.zh-CN.md               # 简体中文版
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                  # 1792×1024 主視覺
│   ├── demo.mp4                  # 15 秒、720p 演示影片（有聲）
│   └── demo.webp                  # 15 秒自動播放 WebP（20 fps）
├── references/
│   ├── studio-workflow.md        # 九階段、DoR/DoD、角色、交接檔
│   ├── 2d-craft.md               # 解析度、精靈部位、幀表、圖層、素材
│   └── quality-gates.md          # 可玩路徑、手感、平衡、效能、存檔
└── examples/
    ├── prompts.md                # 6 條會路由到本技能的 prompt
    └── tiny-arena.html           # 單檔 Canvas 可玩範例（無外部資源）
```

`examples/tiny-arena.html` 是純前端示範：320×180 邏輯解析度、整數縮放、固定時間步長、WASD 或方向鍵移動、收集碎片、避開一個移動中的危險、勝敗與重來。直接用瀏覽器開啟即可，不需要伺服器。

## 獨立性

本專案是 Mousai Atelier 系列的一員，但完全獨立：自帶方法文件、範例與 AGPL-3.0 授權，不引用其他專案，也不要求先安裝任何技能。缺少引擎或美術時，它以單檔切片、程序化角色與檢查表完成交付。版本與發布以本資料夾為單位，可直接抽成獨立倉庫。

## 客製化

可以改：

- `description` 的觸發詞與適用邊界。
- `references/2d-craft.md` 的解析度、色盤與幀表數值。
- `references/quality-gates.md` 的效能與平台門檻。
- `examples/tiny-arena.html` 的玩法，換成你的題材。

不要改壞：

- 最小可玩證明的五個條件（進入、操作、理解後果、勝敗、重來）。
- 固定時間步長與整數縮放這兩個技術前提。
- 品質門檻與失敗模式（這是驗收能成立的依據）。

## 系列導覽

十個專案彼此獨立；你現在看的是第 02 個。只安裝這一個也能完整運作。

| # | 專案 | 一句話 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求變成有鏡頭語言的動畫與影片提示詞 |
| 02 | **Ares Tileforge**（本專案） | 從遊戲企劃到 2D 可玩原型，管手感、關卡與數值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 學術檢索、精讀、寫作、潤色、審稿回覆的完整流水線 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 論文配圖從分析、定風格、出圖到可編輯 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、寫稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海報、信息圖、簡報、Logo、公眾號排版的視覺決策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、風格蒸餾、漫畫分頁與批量出圖質檢 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 變更計畫、合併衝突、架構圖、HTML 原型與 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的製作路線、檢查表與交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、驗證、評測、維護你自己的 Agent Skill |

## 由 OLITHM 製作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img src="https://img.shields.io/badge/OLITHM-olithm.com-FB923C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多專案"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge) 的開源 Agent Skills 系列。若你需要 LLM API 中轉、下載工具、自動化或客製技能，歡迎從官網開始。

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/ares-tileforge&max=100&columns=14" alt="Ares Tileforge · 遊戲原型工坊 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個技能由社群一起打磨：回報觸發錯誤、補充範例、修正文件，都會讓它更可靠。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/ares-tileforge/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

## 授權

本專案以 GNU AGPL-3.0 授權發布。所有文字、示例與程式均為原創；專案內不含其他專案的程式碼，也不標註來源。可自由使用、修改與再發布；若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

Ares Tileforge is a standalone Agent Skill for taking a 2D game from concept to a playable prototype. It borrows studio discipline: phase gates, definitions of ready and done, a smallest playable proof, non-goals, and acceptance evidence recorded in a handoff file. The 2D craft reference covers fixed logical resolution, integer scaling, fixed timesteps, procedural sprite anatomy, animation frame tables, layers, and asset policy. Quality gates check the playable path, game feel, balance, performance, accessibility, save compatibility, and store readiness. A debug stop rule prevents repeated blind fixes. A single-file canvas demo is included and runs without any external assets or services.

---

<details>
<summary>🔎 關鍵詞 / Keywords：2D 遊戲 Agent Skill · 像素遊戲 · Godot · 垂直切片（點開展開）</summary>

**繁中**：2D 遊戲技能、2D 遊戲 Agent Skill、遊戲原型、像素遊戲、精靈圖、tilemap、關卡設計、數值平衡、垂直切片、Godot、Phaser、遊戲手感、存檔除錯、遊戲企劃

**English**: 2d game agent skill · game prototyping · pixel art sprites · tilemap · level design · game balance · vertical slice · godot · phaser · game feel debugging

</details>
