# TODO · 待办事项

> **模块化树形结构** — 每个模块独立子树，可并行推进。与 ROADMAP 互补。
>
> 状态标记：✅ 已完成 · 🔵 进行中 · ⚪ 未开始 · 🔒 被阻塞（标注前置依赖）

---

## Spine · M0 — 基础设施

```
Spine（已完成主体）
├── ✅ 数据合约：Project / Script / Art / Animation / Notes
├── ✅ 合约示例：script-example / art-example / animation-example
├── ✅ 合约文档：CONTRACTS.zh-CN + en
├── ✅ 开发纪律：DEV-DISCIPLINE.zh-CN + en
├── ✅ 开发计划：DEV-PLAN.zh-CN + en
├── ✅ 双语文档体系：LANG_POLICY
└── ⚪ 术语表：主术语表 master-glossary.md（各模块术语汇总后统一整理）
```

---

## Module 1 · 编剧

```
编剧
├── 培训轨道（试点）······································ [P0 · 当前焦点]
│   ├── ✅ OUTLINE.zh-CN + en  — L0→L5 大纲
│   ├── ⚪ 大纲审阅 — 等待 human review 确认
│   │
│   ├── ⚪ L0 内容（概念入门）···························· [大纲确认后立即启动]
│   │   ├── ⚪ 01-what-is-aigc-scriptwriting.zh-CN
│   │   ├── ⚪ 01-what-is-aigc-scriptwriting.en
│   │   ├── ⚪ 02-key-terminology.zh-CN
│   │   ├── ⚪ 02-key-terminology.en
│   │   ├── ⚪ 03-pipeline-position.zh-CN
│   │   ├── ⚪ 03-pipeline-position.en
│   │   ├── ⚪ 04-tools-overview.zh-CN
│   │   └── ⚪ 04-tools-overview.en
│   │
│   ├── ⚪ L1 内容（基础操作）···························· [L0 完成后]
│   │   ├── ⚪ 01-first-task-logline-to-beats.zh-CN + en
│   │   ├── ⚪ 02-first-task-beats-to-scene.zh-CN + en
│   │   ├── ⚪ 03-common-patterns.zh-CN + en
│   │   └── ⚪ 04-understanding-ai-output.zh-CN + en
│   │
│   ├── ⚪ L2 内容（独立作业）···························· [L1 完成后]
│   │   ├── ⚪ 01-standard-workflow.zh-CN + en
│   │   ├── ⚪ 02-character-creation-methodology.zh-CN + en
│   │   ├── ⚪ 03-scene-structure.zh-CN + en
│   │   ├── ⚪ 04-dialogue-writing.zh-CN + en
│   │   ├── ⚪ 05-self-review-checklist.zh-CN + en
│   │   ├── ⚪ case-study-1-good.zh-CN + en
│   │   └── ⚪ case-study-2-bad.zh-CN + en
│   │
│   ├── ⚪ L3 内容（高效产出）···························· [L2 完成后]
│   │   ├── ⚪ 01-batch-production.zh-CN + en
│   │   ├── ⚪ 02-prompt-engineering-advanced.zh-CN + en
│   │   ├── ⚪ 03-style-adaptation.zh-CN + en
│   │   ├── ⚪ 04-troubleshooting.zh-CN + en
│   │   └── ⚪ 05-efficiency-metrics.zh-CN + en
│   │
│   ├── ⚪ L4 内容（品质把控）···························· [L3 完成后]
│   ├── ⚪ L5 内容（方法论输出）·························· [L4 完成后]
│   │
│   ├── ⚪ 辅助资源
│   │   ├── ⚪ heuristics/decision-rules.zh-CN + en  — Agent 可消费决策规则
│   │   ├── ⚪ examples/good/  — 优秀案例库
│   │   ├── ⚪ examples/bad/  — 反面案例库
│   │   ├── ⚪ glossary.zh-CN + en  — 编剧术语表
│   │   └── ⚪ skill-map.zh-CN + en  — 培训→Agent Skill 映射
│   │
│   └── ⚪ 人类测试者验证 ································ [L3 内容完成后]
│
├── Agent Skill 派生 ···································· [培训 L0-L3 完成后]
│   ├── ⚪ dj-script-writer-zh  — 从培训轨道派生（覆写种子 Skill）
│   ├── ⚪ dj-script-writer-en
│   ├── ⚪ dj-script-critic-zh  — 审校 Agent（从 L4 派生）
│   └── ⚪ dj-script-critic-en
│
└── 模块实现 ··········································· [Agent Skill 完成后]
    └── ⚪ Module 1 垂直切片：梗概 → 完整 Script Contract
```

---

## Module 2 · 美术

```
美术
├── 培训轨道 ··········································· [P1 · 可与编剧 L1-L3 并行推进]
│   ├── ⚪ OUTLINE.zh-CN + en
│   ├── ⚪ L0 内容
│   ├── ⚪ L1 内容
│   ├── ⚪ L2 内容
│   ├── ⚪ L3 内容
│   ├── ⚪ 辅助资源：决策规则 / 案例 / 术语表 / skill-map
│   └── ⚪ 人类测试者验证
│
├── Agent Skill 派生
│   ├── ⚪ dj-art-lead-zh + en
│   ├── ⚪ dj-art-character-zh + en
│   ├── ⚪ dj-art-environment-zh + en
│   └── ⚪ dj-art-color-zh + en
│
└── 模块实现
    └── ⚪ Module 2 垂直切片：剧本 → 完整 Art Contract
```

---

## Module 3 · 动画 / 漫剧制作

```
动画
├── 培训轨道 ··········································· [P1 · 可与美术并行推进]
│   ├── ⚪ OUTLINE.zh-CN + en
│   ├── ⚪ L0-L3 内容
│   ├── ⚪ 辅助资源
│   └── ⚪ 人类测试者验证
│
├── Agent Skill 派生
│   ├── ⚪ dj-animation-zh + en
│   └── ⚪ dj-motion-checker-zh + en  — 在已有种子 Skill 上增强
│
└── 模块实现
    └── ⚪ Module 3 垂直切片：剧本+美术 → Animation Contract
```

---

## Module 4 · 配音

```
配音
├── 培训轨道 ··········································· [P2 · 依赖 M1 角色语态数据]
│   ├── ⚪ OUTLINE.zh-CN + en
│   ├── ⚪ L0-L3 内容
│   └── ⚪ 辅助资源
│
├── Agent Skill 派生
│   └── ⚪ dj-voice-zh + en
│
└── 模块实现
    └── ⚪ Module 4 垂直切片
```

---

## Module 5 · 剪辑

```
剪辑
├── 培训轨道 ··········································· [P2]
│   ├── ⚪ OUTLINE.zh-CN + en
│   ├── ⚪ L0-L3 内容
│   └── ⚪ 辅助资源
│
├── Agent Skill 派生
│   └── ⚪ dj-editor-zh + en
│
└── 模块实现
    └── ⚪ Module 5 端到端：素材 → 成片
```

---

## Module 6 · 运营

```
运营
├── 培训轨道 ··········································· [P3]
│   ├── ⚪ OUTLINE.zh-CN + en
│   ├── ⚪ L0-L3 内容
│   └── ⚪ 辅助资源
│
├── Agent Skill 派生
│   └── ⚪ dj-ops-zh + en
│
└── 模块实现
    └── ⚪ Module 6 垂直切片
```

---

## Module 7 · 培训（元模块）

```
培训（元模块）··········································· [跨模块 · 持续积累]
├── 共享知识库
│   ├── ⚪ Prompt Engineering 通用方法论
│   ├── ⚪ 风格一致性控制方法
│   ├── ⚪ 批量生成策略
│   ├── ⚪ AIGC 质检方法
│   ├── ⚪ 带注释的完整项目案例
│   ├── ⚪ Dianjing 工作室风格指南
│   ├── ⚪ 跨角色生产检查清单
│   └── ⚪ 主术语表 master-glossary.md
│
├── 培训体系维护
│   ├── ⚪ 从编剧试点提取「培训轨道开发模板」
│   ├── ⚪ 模板套用到 M2-M6
│   └── ⚪ 培训有效性评估方法
│
└── 中英双轨道
    ├── 🔵 每次 Skill/培训内容更新后：双语独立性审查（翻译趋同检测）
    └── 🔵 每月：双语轨道对比 → 赛马机制融合评估
```

---

## 跨模块 · Cross-cutting

```
跨模块（持续进行）
├── 🔵 开发纪律执行 ····································· [每个 Sprint]
│   ├── 对抗性审查（每次开发前）
│   ├── 中英轨道翻译趋同检测
│   ├── 模块边界模糊检测
│   └── 过度设计信号审查
│
├── 🔵 文档维护 ········································· [持续]
│   ├── 每新增一条培训轨道 → 更新 ROADMAP
│   ├── 每完成一个模块节点 → 更新 TODO（本文件）
│   ├── 每发现新的设计决策 → 更新 MODULES / PHILOSOPHY
│   └── 每积累新术语 → 补充 glossary
│
├── ⚪ 术语表建设 ······································· [随各模块推进]
│   ├── 编剧术语表（随 M1 L0 编写同步）
│   ├── 美术术语表（随 M2 启动同步）
│   ├── 动画 / 配音 / 剪辑 / 运营术语表
│   └── 主术语表汇总（各模块术语表完成后）
│
└── 🔵 每月审查
    ├── DEV-DISCIPLINE 铁律是否需要修订
    ├── 对抗性审查 5 个问题是否仍然有效
    └── TODO 本文件是否需要结构调整
```

---

## 并行开发窗口 · Parallel Windows

```
当前可并行（互不依赖）：
  ├── 编剧 L0 内容编写（8 个文件）
  ├── 美术 OUTLINE 大纲
  ├── 共享知识库 Prompt Engineering 方法论
  └── 编剧术语表

后续并行窗口（各模块培训轨道可独立推进）：
  ├── 编剧 L1-L3  ←→  美术 L0-L3  ←→  动画 OUTLINE
  └── 共享知识库持续建设（随各轨道进展补充）
```

---

## 优先级总览

```
P0 · 立即      → 编剧培训轨道 L0 内容编写
P1 · 短期      → 美术 + 动画培训轨道 + 共享知识库核心方法论
P2 · 中期      → 配音 + 剪辑 + 全部 Agent Skill 派生
P3 · 远期      → 运营 + 部署 + 权限
```

---

## 更新日志

| 日期 | 变更 |
|------|------|
| 2026-07-27 | 重构为模块化树形结构。每模块独立子树，标注并行开发窗口 |
