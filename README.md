<div align="center">
  <img src="assets/banner.jpg" alt="Ares Tileforge — Mousai Atelier 02" width="100%">
</div>

<h1 align="center">Ares Tileforge · 2D Game Forge</h1>

<p align="center"><b>Take a 2D game from concept to a playable vertical slice with studio discipline, not feature-count optimism.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-ares--tileforge-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Ares Tileforge is a standalone Agent Skill for the full 2D game path from concept to playable prototype. It uses phase gates and acceptance evidence so a project does not end up with finished features that nobody has actually played.

- Phase routing across exploration, concept, prototype, vertical slice, production, alpha, beta, launch, and live operations — only the work that belongs to the current phase.
- A smallest playable proof, explicit non-goals, and acceptance evidence recorded in `STUDIO_HANDOFF.md`.
- A 2D technical spec: fixed logical resolution, integer scaling, fixed timestep, sprite frame tables, layers, and parallax.
- Evidence-based gates for game feel, difficulty, performance, accessibility, and save compatibility.
- A debug stop rule: after three failed fixes of the same bug, write `DEBUG_HANDOFF.md` instead of trying a fourth blind patch.

## Who it is for

**Good fit:** Developers building a 2D game who need a playable prototype or vertical slice, teams stuck on sprites, tilemaps, game feel, or saves, and anyone who wants studio-style planning and acceptance criteria.

**Not a fit:** 3D or DCC asset production, game-world fiction writing, or trailer editing. Those are outside this skill's boundary.

## What you get

- A phase diagnosis and the next gate to clear.
- A playable slice that can be entered, controlled, understood, won or lost, and restarted.
- Sprite anatomy and frame tables that match the chosen resolution.
- Level pacing and balance tables tied to failure cost.
- A handoff file that lets the next person continue without a meeting.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/ares-tileforge.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/ares-tileforge?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R ares-tileforge ~/.claude/skills/ares-tileforge

# Codex
mkdir -p ~/.codex/skills
cp -R ares-tileforge ~/.codex/skills/ares-tileforge

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R ares-tileforge .opencode/skills/ares-tileforge
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Build a 2D pixel-art side-scroller. Start with a playable prototype, not a content pipeline.
- Design the level pacing and balance for this game.
- Run a studio-grade quality review on this vertical slice.

The first prompt asks for platform and controls, then produces a smallest playable proof and a single-file slice. The second defines a pacing curve and failure cost before numbers. The third lists reproducible evidence instead of style preferences.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Ares Tileforge · 2D Game Forge 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 900×506, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Ares Tileforge skill to ...”. Then confirm that the installed folder is named `ares-tileforge`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Locate the phase | Exploration through live operations | Phase, next gate, and open questions are written down |
| 2. Inventory | Handoff files, runnable build, existing patterns | Entry point, data flow, and playable scope are clear |
| 3. Define | Player outcome, smallest proof, non-goals, evidence | All four are in the handoff file |
| 4. Implement | One safe slice that follows project patterns | Slice is playable end to end and can fail and restart |
| 5. Gather evidence | Tests, play sessions, screenshots, performance data | Every gate has reproducible evidence |
| 6. Review | Quality thresholds and gap classification | Blockers have reproduction steps and stop conditions |
| 7. Hand off | Updated `STUDIO_HANDOFF.md` / `DEBUG_HANDOFF.md` | The next person can continue from the file alone |

## Quality gates

- The smallest playable proof includes entry, control, consequence, win/loss, and restart.
- Fixed timestep and integer scaling are treated as technical invariants.
- Every quality claim points to a test, a recording, or a measurement.
- Save compatibility and accessibility are checked before store readiness.

## Common failure modes

- A feature list with no playable path.
- Sprites that look fine in isolation but do not animate cleanly.
- Difficulty tuned by feeling instead of failure cost and retry data.
- Repeated blind fixes that erase the reproduction case.

## Repository layout

```text
ares-tileforge/
├── SKILL.md                      # Auto-trigger entry and seven-stage workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                       # AGPL-3.0
├── assets/
│   ├── banner.jpg                # 1600×500 series banner
│   ├── demo.png                  # 1792×1024 key visual
│   ├── demo.mp4                  # 15-second, 720p demo (with audio)
│   └── demo.webp                  # 15-second autoplay WebP (20 fps)
├── references/
│   ├── studio-workflow.md        # Nine phases, DoR/DoD, roles, handoff
│   ├── 2d-craft.md               # Resolution, sprite anatomy, frame tables, layers
│   └── quality-gates.md          # Playable path, feel, balance, performance, saves
└── examples/
    ├── prompts.md                # Six prompts that route here
    └── tiny-arena.html           # Single-file Canvas demo with no external assets
```

## Independence

This repository is one self-contained folder. It does not require an engine, a package manager, or another Mousai Atelier project. The included canvas demo opens directly in a browser; the skill can also follow an existing Godot or Phaser project's patterns.

## Customization

You can change:

- Edit trigger words and boundaries in `description`.
- Change resolution, palette, and frame-table values in `references/2d-craft.md`.
- Adjust performance and platform thresholds in `references/quality-gates.md`.
- Replace the theme and rules in `examples/tiny-arena.html`.

Keep these invariants:

- Keep the five conditions of the smallest playable proof.
- Keep fixed timestep and integer scaling.
- Keep quality gates and failure modes; they are the basis for acceptance.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [**Ares Tileforge** (this project)](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [Telchine Rig](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/ares-tileforge&max=100&columns=14" alt="Ares Tileforge contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/ares-tileforge/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/ares-tileforge/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=ares-tileforge) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/ares-tileforge&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/ares-tileforge&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/ares-tileforge&type=Date" alt="Star history of ares-tileforge" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：2D 遊戲 Agent Skill · 像素遊戲 · Godot · 垂直切片（點開展開）</summary>

**繁中**：2D 遊戲技能、2D 遊戲 Agent Skill、遊戲原型、像素遊戲、精靈圖、tilemap、關卡設計、數值平衡、垂直切片、Godot、Phaser、遊戲手感、存檔除錯、遊戲企劃

**English**: 2d game agent skill · game prototyping · pixel art sprites · tilemap · level design · game balance · vertical slice · godot · phaser · game feel debugging

</details>
