# Spine 数据合约规范

> **Spine 是 Dianjing 所有模块的共同语言。**
>
> 模块不直接调用彼此代码。它们通过 spine 定义的 JSON 数据合约交换信息。  
> 任何实现——人类、Agent、第三方——只要遵守合约，就可以接入 Dianjing 管线。

---

## 合约总览

| 合约 | 文件 | 生产者 | 消费者 |
|------|------|--------|--------|
| **Project** | `project.schema.json` | 人类 / Spine | 全部模块 |
| **Script** | `script.schema.json` | 模块 1（编剧） | M2（美术）、M3（动画）、M4（配音） |
| **Art** | `art.schema.json` | 模块 2（美术） | M3（动画）、M5（剪辑） |
| **Animation** | `animation.schema.json` | 模块 3（动画） | M5（剪辑） |
| **Notes** | `notes.schema.json` | 任一模块 | 任一模块 |

数据流向：

```
Project ──────────────────────────────────────► (全部模块)

Script ──────────► Art ──────────► Animation ──────────► (Editing → Output)
   │                                                    ▲
   └──────────────────► Voice ──────────────────────────┘

Notes ◄──────────► (任意模块之间)
```

---

## Project Contract

**用途：** 项目元数据。所有模块的入口上下文。

**关键字段：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `project_id` | string | 项目唯一标识。作为所有下游合约的引用锚点 |
| `title` | string | 项目标题 |
| `language` | enum | 生产语言：`zh-CN`、`en` 或 `zh-CN+en` |
| `format` | object | 输出规格：类型（漫剧/短片/剧集）、时长、画幅、分辨率 |
| `genre` / `tone` | array | 类型标签和情绪关键词，供 Agent 生成时参考 |
| `style_references` | array | 视觉/风格参考（图片链接、文字描述、URL） |

**设计要点：**
- 项目级别的 `language` 决定默认加载 `skills/zh-CN/` 还是 `skills/en/`
- `format.type` 为 `motion-comic` 时，下游模块采用漫剧范式（更少的帧、微动为主）

---

## Script Contract

**用途：** 剧本和故事数据。从编剧模块交付给美术、动画、配音模块。

**核心结构：**

```
Script
├── beat_sheet          → 三幕节拍表（故事骨架）
│   └── acts[]
│       └── beats[]
├── characters[]        → 角色定义（所有下游模块消费）
│   ├── voice_profile   → 配音模块消费
│   ├── physical_description → 美术模块消费
│   └── relationships[] → 所有模块参考
├── world               → 世界观定义
│   └── locations[]     → 场景定义 + 视觉锚点
└── scenes[]            → 场景序列
    └── content         → 剧本正文（格式化的元素序列）
```

**关键设计决策：**

1. **角色的双重定义**
   - `voice_profile` — 语态/语气特征（给配音 Agent）
   - `physical_description` — 视觉特征**提示**（给美术 Agent 作为生成输入，不是最终设计）

2. **场景内容的灵活格式**
   - `content.format` 可以是 `screenplay`（传统剧本）或 `motion-comic-panel`（漫剧面板描述）
   - `elements[]` 中每条元素标注了 `type`（action / dialogue / parenthetical / shot_note / panel_description），下游模块按需消费

3. **hero scene 标记**
   - `is_hero_scene: true` 的场景意味着这是「名场面」，下游模块应分配更多生成资源和人工关注

4. **AIGC 溯源**
   - `generation_metadata` 记录生成 Agent、模型、人工精选信息——确保可复现

---

## Art Contract (Settei)

**用途：** 视觉设计资产。从美术模块交付给动画模块和剪辑模块。

**核心结构：**

```
Art
├── characters[]        → 角色视觉设定集（settei）
│   └── design_sheet
│       ├── turnarounds[]    → 多角度视图
│       ├── expressions[]    → 表情表（情绪 × 强度）
│       ├── costume_variants[]→ 服装变体（按场景绑定）
│       ├── color_palette    → 角色色板（用于一致性检测）
│       └── proportion_guide → 比例参考
├── environments[]      → 场景背景设计
│   └── backgrounds[]   → 每个时间段的背景图
├── props[]             → 道具设计
└── color_script        → 色彩剧本（场景 → 主色调映射）
```

**关键设计决策：**

1. **变体管理（AIGC 核心）**
   - 每张图都携带 `variants[]` — 列出生成的所有变体
   - `is_human_selected: true` 标记人类精选的版本
   - `rejected_reason` 记录拒绝原因——形成经验数据供模块 C（培训）消费

2. **角色与服装的场景绑定**
   - `costume_variants[].scene_ids` 指定该服装变体在哪些场景中使用
   - 动画模块生成帧时可按场景自动切换角色服装

3. **色彩剧本**
   - `color_script.scene_palettes` 为每个场景定义主色调
   - `global_palette` 定义项目级色彩常量（阴影色、高光色、情绪色映射）
   - 动画模块生成帧时使用这些色板确保色调一致性

4. **一致性检查点**
   - `consistency_checkpoint` 引用模型检查点或种子——确保同一项目内角色风格稳定

---

## Animation Contract

**用途：** 画面序列和运动数据。从动画模块交付给剪辑模块。

**核心结构：**

```
Animation
├── production_mode     → 生产质量模式
│   ├── "motion-comic"  → 漫剧模式（默认）: 少量静止帧 + 微动
│   ├── "on-twos"       → 一拍二
│   └── "on-ones"       → 一拍一
├── shots[]             → 镜头序列
│   ├── frames[]        → 帧序列（漫剧模式: 1–8 帧/镜头）
│   │   ├── variants[]  → 每帧的生成变体 + 人工选择
│   │   ├── dialogue_in_frame → 帧内对白（对口型/字幕对齐）
│   │   └── consistency_score → 与 settei 的一致性分数
│   ├── camera_motion   → 镜头运动（推拉摇移 + 缓动）
│   └── overlay_effects → 叠加特效（晕影、胶片颗粒、速度线等）
└── global_style        → 全局后期参数（调色预设、转场风格）
```

**关键设计决策：**

1. **漫剧模式是核心范式**
   - `production_mode: "motion-comic"` 时，每个镜头通常只有 1–8 帧
   - 通过 `camera_motion`（Ken Burns 效果 / 视差）给静态帧添加动态感
   - 避免传统动画的逐帧负担

2. **批量生成 + 人工精选**
   - `variants_per_frame` 控制每帧生成多少个变体（默认 5）
   - 人类从中筛选最佳版本，标记 `is_human_selected`
   - 被拒绝的版本记录 `rejected_reason`——这些数据反哺培训模块

3. **帧内对白绑定**
   - `dialogue_in_frame` 将每句对白精确绑定到帧和时间偏移
   - 剪辑模块用此数据做字幕对齐和音频同步

4. **一致性自动检测**
   - `consistency_score` 是模块 3 内部自动计算的帧与 settei 的一致性评分
   - 低于阈值时自动标记 `retake` 状态供人工审查

5. **叠加特效（lean VFX）**
   - `overlay_effects` 提供了有限的视觉增强（晕影、颗粒、速度线）
   - 不需要复杂 VFX 管线——适合漫剧的体积和质量要求

---

## Notes Contract

**用途：** 审片笔记和返修请求。模块间交换的「质检语言」。

**字段重点：**

| 字段 | 说明 |
|------|------|
| `target` | 笔记的目标对象（project / script-scene / art-character / animation-shot / animation-frame 等） |
| `severity` | `critical`（阻塞下游）、`major`、`minor`、`suggestion` |
| `category` | 问题分类：连续性错误、造型偏离、色彩不匹配、节奏问题、对白错误等 |
| `status` | `open` → `in-progress` → `resolved` / `wont-fix` |
| `thread` | 讨论线程（可追溯的对话记录） |

**使用方式：**
- 任何模块可以对任何其他模块的输出发送 Notes
- 接收方模块根据 Notes 触发 retake 或修改
- 所有 Notes 带时间戳和版本追踪，形成可审计的质量记录

---

## 版本策略

```
MAJOR.MINOR.PATCH

MAJOR — 不兼容变更：旧消费者无法读取新 schema
MINOR — 新增可选字段；旧消费者仍可工作
PATCH — 文档修正、示例更新、字段描述澄清
```

当前版本（2026-07-27）：

| 合约 | 版本 |
|------|------|
| Project | 0.1.0 |
| Script | 0.1.0 |
| Art | 0.1.0 |
| Animation | 0.1.0 |
| Notes | 0.1.0 |

---

## 如何使用合约（模块开发者指南）

### 如果你在开发模块 1（编剧）

**你的输出必须符合 Script Contract。**  
生成 JSON 时，用 `script.schema.json` 验证。下游模块靠这些字段消费你的输出。

**你不需要关心：**
- Art Contract 的内部结构（那是美术模块的事）
- Animation Contract 的 camera_motion 字段（那是动画模块的事）

**你需要确保：**
- `characters[].char_id` 在整个项目中唯一——它们是下游模块的引用锚点
- `world.locations[].loc_id` 唯一且稳定
- `characters[].voice_profile` 足够详细，配音模块能据此演绎角色
- `characters[].physical_description` 足够具体，美术模块能据此生成角色设计

### 如果你在开发模块 2（美术）

**你的输入来自 Script Contract，你的输出必须符合 Art Contract。**

**你需要消费：**
- `Script.characters[].physical_description` → 生成角色设定图
- `Script.world.locations[]` → 生成场景背景
- `Script.scenes[]` 的场景信息 → 构建 color_script

**你需要确保：**
- 每个角色的 `char_id` 与 Script Contract 一致
- 每张图都携带 `variants[]` 和 `is_human_selected`——这是 AIGC 工作流的核心
- `color_script.scene_palettes` 覆盖所有场景

### 如果你在开发模块 3（动画）

**你的输入来自 Script Contract + Art Contract。你的输出必须符合 Animation Contract。**

**你需要消费：**
- `Script.scenes[]` → 知道要生成哪些场景/镜头
- `Art.characters[].design_sheet` → 角色一致性约束
- `Art.environments[].backgrounds[]` → 场景背景
- `Art.color_script` → 每场的色板

**你需要确保：**
- 每个 shot 的 `scene_number` 对应正确的 Script 场景
- 每帧（在 `motion-comic` 模式下）附带 `variants[]` + `is_human_selected`
- `camera_motion` 定义清晰、可执行
- 帧内的 `dialogue_in_frame` 与 Script 对白对齐
