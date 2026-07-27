# Dianjing · 点睛

**We don’t just draw the dragon. We dot the eye.**  
**不只画龙，更要点睛。**

> An AI agent–driven full-pipeline animation studio.  
> AI Agent 驱动的全流程动画工作室。

[![Status: Early](https://img.shields.io/badge/status-early%20scaffold-yellow.svg)](#status)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg)](#license)

---

## What is Dianjing?

**Dianjing** (点睛) takes its name from the classical Chinese idiom *huà lóng diǎn jīng* — *paint the dragon, dot the eyes*. In the legend, a painted dragon remains still until the eyes are dotted; then it breaks free of the wall and flies.

That is the problem animation has always been solving: not merely drawing form, but **granting the illusion of life**.

Dianjing is building an **agent-orchestrated studio plugin framework**. Each module (scriptwriting, art, animation, voice, editing, operations, training) maps to a real-world industry unit and can run independently or as part of the full stack. The production paradigm is **AIGC-native motion comic** — AI generates 90%+ of content; humans direct, curate, and refine. The system's job is to **dot the eye**: make the work *live*.

Dianjing 正在构建一个 **Agent 编制的动画工作室插件框架**。每个模块（编剧、美术、动画、配音、剪辑、运营、培训）对应一个现实产业单元，可以独立运行，也可以在完整堆栈中协作。制作范式采用 **AIGC 原生的漫剧/动态漫画** 生产方式——AI 生成 90%+ 内容，人类负责导演、精选与精修。系统的最终职责是**点睛**：让作品「活」起来。

| | English | 中文 |
|---|---|---|
| **Name** | Dianjing | 点睛 |
| **Origin** | “Dot the eye” of the dragon | 画龙点睛 |
| **Promise** | Form is not enough; life is the point | 形未足，神为要 |
| **Shape** | Full-pipeline animation studio OS | 全流程动画工作室系统 |

---

## Why this name

- **Chinese root, global legibility** — A public cultural idiom, not a person or studio name. One short story and anyone understands it.
- **Animation’s real job** — Matches *The Illusion of Life* at the level of craft philosophy, in two syllables.
- **Built for agents** — Pipeline stages can *draw the dragon*; Dianjing exists to **point the eye** — performance, timing, appeal, and final aliveness.
- **Our rules** — No borrowing living legends’ names or other studios’ brands. We stand on craft language and shared culture.

---

## Vision (short)

1. **Intent first** (*意在笔先*) — Plan before pixels.
2. **Crew, not chatbot** — Roles: board, layout, key, inbetween, color, shoot/comp, director notes, retake.
3. **Life over frames** — Metrics matter; *qì yùn* (气韵) / appeal matters more.
4. **Retake is normal** — Industrial honesty: review loops are first-class.
5. **Chinese studio, open craft** — Born from Chinese animation practice; speak to the world.

Longer notes: [docs/VISION.en.md](./docs/VISION.en.md) · [docs/PHILOSOPHY.en.md](./docs/PHILOSOPHY.en.md) · [docs/MODULES.en.md](./docs/MODULES.en.md)  
中文: [docs/VISION.zh-CN.md](./docs/VISION.zh-CN.md) · [docs/PHILOSOPHY.zh-CN.md](./docs/PHILOSOPHY.zh-CN.md) · [docs/MODULES.zh-CN.md](./docs/MODULES.zh-CN.md)

### Language · 语言

Dianjing is **natively bilingual**. Every document has Chinese (`.zh-CN.md`) and English (`.en.md`) versions. Agent Skills are maintained in `skills/zh-CN/` and `skills/en/` as independent tracks — optimized for native speakers of each language, not translations.

**点睛原生支持中英双语。** 所有文档均有中文和英文独立版本。Agent 技能在 `skills/zh-CN/` 和 `skills/en/` 中作为独立轨道维护——各自针对母语环境优化，不是互相翻译。

See [docs/LANG_POLICY.md](./docs/LANG_POLICY.md) for the full policy.

---

## Status

**Early scaffold.** Repository, identity, and project texts are in place. Runtime pipeline and agents are **not** implemented yet. Architecture and stack will be decided in upcoming design discussions.

```
dianjing/
├── README.md                   # You are here (bilingual)
├── CONTRIBUTING.md             # English (GitHub convention)
├── CODE_OF_CONDUCT.md          # English (GitHub convention)
├── AGENTS.md                   # English (GitHub convention)
├── docs/
│   ├── LANG_POLICY.md          # 语言策略 · Bilingual policy
│   ├── MODULES.en.md           # Module boundaries (plugin framework)
│   ├── MODULES.zh-CN.md        # 模块边界（插件框架）
│   ├── VISION.en.md            # English
│   ├── VISION.zh-CN.md         # 中文
│   ├── PHILOSOPHY.en.md        # English
│   ├── PHILOSOPHY.zh-CN.md     # 中文
│   ├── ROADMAP.en.md           # English
│   ├── ROADMAP.zh-CN.md        # 中文
│   ├── ARCHITECTURE.en.md      # English
│   ├── ARCHITECTURE.zh-CN.md   # 中文
│   ├── CONTRIBUTING.zh-CN.md   # 中文
│   ├── CODE_OF_CONDUCT.zh-CN.md# 中文
│   └── AGENTS.zh-CN.md         # 中文
├── skills/
│   ├── en/                     # English Agent Skills
│   │   ├── script-writer/
│   │   └── motion-checker/
│   └── zh-CN/                  # 中文 Agent Skills
│       ├── script-writer/
│       └── motion-checker/
└── .github/
    └── ISSUE_TEMPLATE/
```

---

## Principles (working)

| # | Principle | Note |
|---|-----------|------|
| 1 | **点睛 / Dot the eye** | Ship aliveness, not only assets |
| 2 | **意在笔先 / Intent first** | Spec → board → keys → finish |
| 3 | **形神兼备 / Form and spirit** | Consistency *and* performance |
| 4 | **一拍二 / On twos by default** | Production-aware defaults; on-ones when it earns it |
| 5 | **动检 · 修型 · 重康** | Check, fix model, retake — closed quality loop |
| 6 | **留白 / Ma** | Timing and silence are design materials |

---

## Non-goals (for now)

- Not a single-model “demo reel generator” wrapper
- Not a clone of any existing studio brand or toolchain name
- Not locked to one renderer, one style, or one region’s market only

---

## Contributing

We are not open for large external feature dumps yet, but ideas, issues, and design critique are welcome once discussions start.

See [CONTRIBUTING.md](./CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

---

## License

**Proprietary — All Rights Reserved.**

This project is not open source. It contains trade secrets and proprietary methodologies of its owner. Unauthorized use, distribution, or reproduction is prohibited.

**闭源项目 — 保留所有权利。**

本项目为非开源项目，包含所有者的商业秘密和专有方法论。未经授权，禁止使用、分发或复制。

---

## Origin line

> 画龙而不点睛，犹之无魂。  
> A dragon without the dotted eye is a body without a soul.

**Dianjing** — *dot the eye.*
