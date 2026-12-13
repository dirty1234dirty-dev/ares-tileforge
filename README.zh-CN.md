<p align="center">
  <img src="assets/banner.jpg" alt="Ares Tileforge — Mousai Atelier 02" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-ares--tileforge-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-FB923C?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/ares-tileforge?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# 游戏锻造厂 · Ares Tileforge

> Mousai Atelier（缪思工坊）系列第 02 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge) 制作。


把「想做一个游戏」变成「今天就能玩到的一个切片」，并用证据决定下一步。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

Ares Tileforge 是一个可自动触发的 Agent Skill，处理 2D 游戏从企划到可玩原型的完整链路。它用工作室式的阶段与验收纪律，避免「功能写完但没人玩过」的常见结局：

- 判定阶段（探索、概念、原型、垂直切片、量产、Alpha、Beta、上市、营运），只做当前阶段该做的事。
- 定义最小可玩证明、非目标与验收证据，写进 `STUDIO_HANDOFF.md`。
- 给出 2D 技术规格：固定逻辑分辨率、整数缩放、固定时间步长、精灵帧表、图层与视差。
- 用证据验收手感、难度、性能、无障碍与存盘兼容，而不是凭感觉。
- 同一个 bug 修三次仍失败时，启动调试停损与 `DEBUG_HANDOFF.md`。

**适合谁**：正在做 2D 游戏、需要可玩原型或垂直切片的人；被精灵图、tilemap、手感与存盘问题卡住的人；想用工作室纪律整理企划与验收的人。

**不适合谁**：要做 3D 或 DCC 资产的人；只想写游戏世界观小说的人；要剪游戏预告片的人。这些需求会超出本技能的边界。

## 30 秒安装

每个项目都是独立文件夹。安装时把文件夹拷贝到 Agent 的 skills 目录，并将名称改为技能名 `ares-tileforge`。

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/ares-tileforge.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R ares-tileforge ~/.claude/skills/ares-tileforge

# Codex
mkdir -p ~/.codex/skills
cp -R ares-tileforge ~/.codex/skills/ares-tileforge

# OpenCode（放在项目内）
mkdir -p .opencode/skills
cp -R ares-tileforge .opencode/skills/ares-tileforge
```

其他支持 Agent Skills 的客户端，把同一个文件夹放进它的 skills 目录即可，实际路径以该客户端官方文档为准。安装后开新会话，直接描述你的游戏需求。

不需要安装任何套件。技能不依赖特定引擎；有 Godot 或 Phaser 项目时会沿用项目既有模式，没有时会用单档 Canvas 切片验证玩法。

## 快速开始

以下是可直接照抄的说法：

- 做一个 2D 像素风横向滚动条游戏，先给我可玩原型
- 帮我设计这个游戏的关卡和数值平衡
- 给这个垂直切片做一次工作室级品质审查

第一句会先问平台与操作，再给最小可玩证明与单档切片；第二句会先定节奏曲线与失败成本，再给数值表；第三句会列出可重跑的证据，而不是风格喜好。

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Ares Tileforge 15 秒自动播放演示" width="100%"></a>
</p>

900×506、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

Agent 只读 `SKILL.md` 的 `name` 与 `description`。本技能的描述包含：

1. 能力：从企划到 2D 可玩原型、垂直切片、精灵图与 tilemap 规格、关卡与数值、存盘与闪退排查。
2. 英文意图：`Use when the user asks for a 2D game prototype, pixel-art sprite ...`。
3. 触发词：游戏、2D、像素风、精灵图、sprite、tilemap、关卡、数值平衡、godot、phaser、可玩原型、游戏企划、垂直切片、存盘、闪退、游戏手感、vertical slice。

要调整触发范围，只改 `description`。如果常被 3D 或纯美术需求误触发，把「不适用」的边界写得更明确，或移除过于通用的词。

## 工作流

| 阶段 | 做什么 | 完成条件 |
|---|---|---|
| 1 判定阶段 | 认出探索到营运的哪一段 | 写出阶段、下一个 gate、要回答的问题 |
| 2 盘点 | 读交接档、跑起来、找既有模式 | 能说出入口、数据流与可玩范围 |
| 3 定义 | 玩家成果、最小证明、非目标、证据 | 四项写进交接档 |
| 4 实作 | 只做一个安全切片，沿用项目模式 | 切片从头玩到尾，可失败可重来 |
| 5 证据 | 测试、实玩、截屏、性能数据 | 每项验收都有可重跑证据 |
| 6 审查 | 对照品质门槛，缺口分类 | 阻挡项有重现步骤与停损条件 |
| 7 交接 | 更新 `STUDIO_HANDOFF.md` / `DEBUG_HANDOFF.md` | 下一个人只读档就能接手 |

## 目录结构

```text
ares-tileforge/
├── SKILL.md                      # 自动触发入口与七阶段工作流
├── README.md                     # English guide
├── README.zh-TW.md               # 你在读的这一页
├── README.zh-CN.md               # 简体中文版
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                  # 1792×1024 主视觉
│   ├── demo.mp4                  # 15 秒、720p 演示视频（有声）
│   └── demo.webp                  # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── studio-workflow.md        # 九阶段、DoR/DoD、角色、交接档
│   ├── 2d-craft.md               # 分辨率、精灵部位、帧表、图层、素材
│   └── quality-gates.md          # 可玩路径、手感、平衡、性能、存盘
└── examples/
    ├── prompts.md                # 6 条会路由到本技能的 prompt
    └── tiny-arena.html           # 单档 Canvas 可玩范例（无外部资源）
```

`examples/tiny-arena.html` 是纯前端示范：320×180 逻辑分辨率、整数缩放、固定时间步长、WASD 或方向键移动、收集碎片、避开一个移动中的危险、胜败与重来。直接用浏览器打开即可，不需要服务器。

## 独立性

本项目是 Mousai Atelier 系列的一员，但完全独立：自带方法文档、范例与 AGPL-3.0 授权，不引用其他项目，也不要求先安装任何技能。缺少引擎或美术时，它以单档切片、进程化角色与检查表完成交付。版本与发布以本文件夹为单位，可直接抽成独立仓库。

## 客制化

可以改：

- `description` 的触发词与适用边界。
- `references/2d-craft.md` 的分辨率、色盘与帧表数值。
- `references/quality-gates.md` 的性能与平台门槛。
- `examples/tiny-arena.html` 的玩法，换成你的题材。

不要改坏：

- 最小可玩证明的五个条件（进入、操作、理解后果、胜败、重来）。
- 固定时间步长与整数缩放这两个技术前提。
- 品质门槛与失败模式（这是验收能成立的依据）。

## 系列导览

十个项目彼此独立；你现在看的是第 02 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | **Ares Tileforge**（本项目） | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img src="https://img.shields.io/badge/OLITHM-olithm.com-FB923C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/ares-tileforge&max=100&columns=14" alt="Ares Tileforge · 游戏原型工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/ares-tileforge/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。所有文本、示例与程序均为原创；项目内不含其他项目的代码，也不标注来源。可自由使用、修改与再发布；若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Ares Tileforge is a standalone Agent Skill for taking a 2D game from concept to a playable prototype. It borrows studio discipline: phase gates, definitions of ready and done, a smallest playable proof, non-goals, and acceptance evidence recorded in a handoff file. The 2D craft reference covers fixed logical resolution, integer scaling, fixed timesteps, procedural sprite anatomy, animation frame tables, layers, and asset policy. Quality gates check the playable path, game feel, balance, performance, accessibility, save compatibility, and store readiness. A debug stop rule prevents repeated blind fixes. A single-file canvas demo is included and runs without any external assets or services.

---

<details>
<summary>🔎 关键词 / Keywords：2D 游戏 Agent Skill · 像素游戏 · Godot · 垂直切片（点开展开）</summary>

**繁中**：2D 游戏技能、2D 游戏 Agent Skill、游戏原型、像素游戏、精灵图、tilemap、关卡设计、数值平衡、垂直切片、Godot、Phaser、游戏手感、存盘调试、游戏企划

**English**: 2d game agent skill · game prototyping · pixel art sprites · tilemap · level design · game balance · vertical slice · godot · phaser · game feel debugging

</details>
