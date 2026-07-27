# Language Policy · 语言策略

## Principle

**Dianjing is natively bilingual.** The system is designed to operate entirely in Chinese (zh-CN) or entirely in English (en), with Chinese being the default and primary target for production workflows.

**Dianjing 原生双语言系统。** 系统设计为可以在纯中文（zh-CN）或纯英文（en）语境下运行，中文是默认且主要的生产工作流目标语言。

---

## Why this matters · 为什么需要这个策略

| Reason | Detail |
|--------|--------|
| **中文母语工作室友好** | 国内动画制作团队不应被迫在英文 prompt 环境下工作。中式车间黑话（动检、修型、一拍二、律表）是行业知识的载体，中文 Agent 技能必须原生承载这些术语 |
| **Agent 语境一致性** | Agent 若在中文技能定义 + 中文 prompt 下运行，思考链与输出均保持在中文语境，减少翻译损耗 |
| **国际化不妥协** | 全球贡献者不应被中文门槛阻挡。英文技能版本独立维护，语法、术语、工作流完全适配英文动画工业语境 |
| **双轨并行，非翻译字幕** | 中文版本和英文版本是**两个独立维护的技能实体**，不是互相翻译。它们共享同一个数据模型（Spine），但各自的 prompt、启发式规则、参考范例均针对母语环境优化 |

---

## File convention · 文件约定

```
文件命名规则：{basename}.{lang}.md

Examples:
  docs/ARCHITECTURE.en.md      # English architecture spec
  docs/ARCHITECTURE.zh-CN.md   # 中文架构规格
  docs/VISION.en.md            # English vision
  docs/VISION.zh-CN.md         # 中文愿景

  skills/en/{role}/skill.md    # English skill definition
  skills/zh-CN/{role}/skill.md # 中文技能定义
```

**Root-level files (README.md, LICENSE) without language suffix** are the canonical public-facing entry point. README.md is bilingual inline.

---

## Runtime language selection · 运行时语言选择

```
DJ_LANG=zh-CN   → Agent 加载 skills/zh-CN/ 下的全部技能
                   所有 Agent prompt 使用中文模板
                   术语系统使用中文动画工业词汇
                   输出产物（剧本、Notes、settei）默认中文

DJ_LANG=en      → Agent 加载 skills/en/ 下的全部技能
                   所有 Agent prompt 使用英文模板
                   术语系统使用英文动画工业词汇
                   输出产物默认英文
```

The two language tracks **never mix at skill level**. A zh-CN Agent does not reference en skill content, and vice versa.

---

## What MUST be bilingual · 哪些必须双语

| Artifact | zh-CN | en | Note |
|----------|-------|-----|------|
| 项目理念/愿景 | ✅ | ✅ | VISION, PHILOSOPHY |
| 架构设计文档 | ✅ | ✅ | ARCHITECTURE, data model specs |
| 路线图 | ✅ | ✅ | ROADMAP |
| 贡献指南 | ✅ | ✅ | CONTRIBUTING |
| 行为准则 | ✅ | ✅ | CODE_OF_CONDUCT |
| Agent 协作者指南 | ✅ | ✅ | AGENTS |
| **Agent Skills** | ✅ | ✅ | **Critical — this is the agent runtime** |
| 代码注释 | — | ✅ | English preferred for code (tooling standard) |
| Git commit 消息 | — | ✅ | English (Conventional Commits) |
| README | ✅ 内联双语 | ✅ inline | Single file, both languages |

---

## Skill file structure · 技能文件结构

Each skill directory contains:

```
skills/{lang}/{role}/
├── skill.md          # Main skill definition in {lang}
├── heuristics/       # Decision rules, checklists (optional)
│   └── *.md
└── examples/         # Annotated reference cases (optional)
    └── *.md
```

The `skill.md` is the canonical entry point loaded by the Agent runtime.

---

## Ownership · 维护责任

- 中文技能版本由中文母语维护者编写和维护，不是从英文翻译
- 英文技能版本由英文母语维护者编写和维护，不是从中文翻译
- 架构文档的双语言版本应由同一作者或 reviewer 确保**语义等价**（不是逐字翻译，而是同一设计意图在两种语言中的最优表达）
- 当两个语言版本的信息不一致时，**以源语言版本（该文档最初创作时使用的语言）为准**，并及时修复另一版本

---

## Boot order · 启动顺序

1. Seed both `skills/zh-CN/` and `skills/en/` with parallel initial skill packs
2. Develop Module 1 (Scriptwriting) agents in zh-CN first (domestic team default)
3. Port to en when the skill pattern is stable
4. For new roles going forward: write zh-CN skill first, then en — or the reverse for English-first features

---

## 命名约定速查

| 概念 | 中文术语 | English term |
|------|----------|--------------|
| 项目名 | 点睛 | Dianjing |
| 工作室脊柱 | 工作室脊柱 | Studio Spine |
| 动检 | 动检 | Motion Checker |
| 修型 | 修型 | Model Fixer |
| 重康/返修 | 重康/返修 | Retake |
| 一拍二 | 一拍二 | On Twos |
| 律表 | 律表 | Timing Chart |
| 摄影表 | 摄影表 | Exposure Sheet |
| 色指定 | 色指定 | Color Designation |
| 分镜 | 分镜 | Storyboard / Conte |
| 原画 | 原画 | Key Animation / Genga |
| 动画(中间帧) | 动画/中割 | Inbetween / Douga |
| 设定 | 设定 | Settei / Model Sheet |
| 演出 | 演出 | Performance Direction |
