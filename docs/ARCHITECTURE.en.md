# Architecture · 架构

> **Canonical module boundaries:** [MODULES.en.md](./MODULES.en.md)  
> **中文版:** [ARCHITECTURE.zh-CN.md](./ARCHITECTURE.zh-CN.md)

Dianjing's agent crew is organized as a **collective plugin framework** — each module is independently viable, and they coordinate through shared data contracts.

This document describes the agent role inventory within each module. For module philosophy, boundaries, and the AIGC-native production paradigm, see [MODULES.en.md](./MODULES.en.md).

```
                ┌─────────────────────────────────────────────┐
                │              STUDIO SPINE                    │
                │  Project · Sequence · Cut · Version · Note   │
                └───────────────────┬─────────────────────────┘
                                    │
    ┌───────────────────────────────┼───────────────────────────────┐
    │                               │                               │
    ▼                               ▼                               ▼
┌──────────┐              ┌──────────────────┐            ┌──────────────────┐
│  PRE-PRO │              │    BASE STUDIO    │            │  POST-PRO + OPS  │
│ (extend) │              │  (launch first)   │            │    (extend)      │
└──────────┘              └──────────────────┘            └──────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
                    ▼                               ▼
          ┌─────────────────┐            ┌─────────────────────┐
          │   MODULE 1      │            │      MODULE 2       │
          │   编剧 · 剧本    │◄──────────►│    制作 · Production │
          │  Scriptwriting  │   handoff   │                     │
          └─────────────────┘            └─────────────────────┘
                                                  │
                          ┌───────────────────────┼───────────────────────┐
                          │           │           │           │           │
                          ▼           ▼           ▼           ▼           ▼
                       导演        美术        动画        配音        剪辑
                     Director     Art       Animation    Voice      Editing
```

---

## Module 0 — Studio Spine (shared infra)

**All modules sit on a shared data layer.**

| Component | Role |
|-----------|------|
| **Project graph** | Project → Sequence → Scene → Cut — the production tree |
| **Artifact registry** | Versioned outputs: board, layout, keys, color, comp, audio |
| **Note & retake bus** | Typed review notes attached to cuts, with owners, resolutions, and diffs |
| **Continuity contracts** | Character settei, palette, world rules — gated before any frame |
| **Cost/timing sheet** | 律表 / 摄影表 as machine-readable data, not comments |

This spine is **M0** and must exist before agent roles produce meaningful, versioned work. Until then, agents generate throwaway.

---

## Module 1 — 编剧 · Scriptwriting (BASE)

> Story conception through formatted shooting script.  
> 从创意到分场剧本。

### Roles (agents)

| Agent | 中文 | Responsibility |
|-------|------|----------------|
| **Story Architect** | 故事架构师 | Narrative beats, structure, arcs — "what happens and in what order" |
| **Character Designer** | 角色设计师 | Bios, motivations, arcs, voice tone — *not* visual model sheets (that's Art) |
| **World Builder** | 世界观构建师 | Setting rules, lore, constraints — the sandbox physics |
| **Script Writer** | 剧作家 | Formatted screenplay with scene headings, action lines, dialogue |
| **Script Critic** | 剧本审校 | Logic holes, pacing, dialogue authenticity, continuity with character/world specs |

### Handoff to Production

```
Script Module output:
  ├── formatted script (scene-level)
  ├── character briefs (for Art / Voice agents)
  ├── world rulebook (for consistency checks)
  └── beat timing estimates (for 摄影表 seeding)
```

---

## Module 2 — 制作 · Production (BASE)

> From script to reviewable cut. The engine room.  
> 从剧本到可审片的镜头。全流程核心。

### Sub-modules (parallel + sequential)

#### 2A — 导演 · Director

| Agent | Role |
|-------|------|
| **Shot Designer** | Break scene into shots; camera angles, focal length, movement |
| **Performance Director** | Acting notes per character per shot; emotional arc within cuts |
| **Timing Supervisor** | Cut-level pacing; where to hold, where to accelerate; seeds 律表 |

#### 2B — 美术 · Art

| Agent | Role |
|-------|------|
| **Visual Style Lead** | Style frames, color script, mood boards |
| **Character Art** | Model sheets, turnarounds, expression sheets, costume variants |
| **Background / Environment** | BGs per scene, lighting keys, atmosphere |
| **Prop & FX Design** | Key objects and effects design |
| **Color Designer** | Palette binding per scene/shot; 色指定 |

#### 2C — 动画 · Animation

| Agent | Role |
|-------|------|
| **Layout** | Scene blocking, camera placement, rough spatial composition |
| **Key Pose** | Extreme poses; squash/stretch, anticipation, staging |
| **Inbetween** | 中割 / 动画 — fill the gaps between keys |
| **Motion Checker** | 动检 — QC: arcs, spacing, volumes, errors |
| **Model Fixer** | 修型 — correct off-model frames to match settei |

#### 2D — 配音 · Voice

| Agent | Role |
|-------|------|
| **Dialogue Performer** | Line delivery with character voice profiles |
| **Lip Sync** | Match phonemes to mouth shapes; timing alignment |
| **ADR / Retake** | Re-record flagged lines with director notes |

#### 2E — 剪辑 · Editing

| Agent | Role |
|-------|------|
| **Assembly Editor** | Assemble cuts into sequence per script + shot plan |
| **Timing Editor** | Fine-tune cuts; rhythm, reaction beats, 間 / ma |
| **Sound Sync** | Align dialogue, SFX, ambience to picture |
| **Titles / Graphics** | Credit sequences, on-screen text, motion graphics |

### Production workflow (simplified)

```
Script handoff
  → Shot Designer + Art Lead parallel start
    → Layout → Key Pose → Inbetween → Motion Check → Model Fix
      → Color + Composite
        → Assembly Edit → Timing Edit → Review
          → (Notes → Retake loop back to relevant agent)
```

---

## Expandable Modules

### Module A — 前期 · Pre-Production Planning

> 项目策划、调研、可行性研究

| Agent | Role |
|-------|------|
| **Market Researcher** | Audience analysis, genre landscape, platform fit |
| **Reference Gatherer** | Visual references, style precedents, cultural accuracy sources |
| **Feasibility Analyst** | Budget envelope, timeline estimate, tech readiness |
| **Pitch Builder** | Deck, teaser, logline — for internal or external buy-in |

### Module B — 后期运营 · Post-Production & Operations

> 发行发布、观众运营、粉丝生态

| Agent | Role |
|-------|------|
| **Format Prep** | Platform-specific encode, subtitle embedding, aspect ratio variants |
| **Trailer / Promo** | Cut-downs, highlights, marketing hooks |
| **Distribution Pipeline** | Upload, metadata, platform scheduling |
| **Community Agent** | Fan interaction, feedback classification, sentiment mapping |
| **Analytics** | Performance metrics → feed back to future pre-pro planning |

### Module C — 培训与知识 · Training & Knowledge System

> 每个环节的专业 Agent Skill + 经验方法论的记忆与检索

This is the **meta-module** — it doesn't produce shots; it makes every other agent better over time.

| Component | Description |
|-----------|-------------|
| **Role Skill Pack** | Per-agent-role skill definitions: best practices, checklists, heuristics, style guides |
| **Studio Memory** | Indexed experience cases — "last time we did X, Y worked / Z broke" |
| **Methodology KB** | Production methodology documents; retrievable by agents at decision points |
| **Critique Corpus** | Annotated retake history — what was flagged and why |
| **Onboarding Pipeline** | When a new agent role is added, seed its skill pack from existing veterans |
| **Style Transfer Memory** | Studio-specific signature patterns (timing feel, color philosophy, editing rhythm) |

### Why Module C matters for Dianjing

In a traditional studio, knowledge lives in:
- The director's taste
- The veteran animator's "hand"
- The producer's gut on scheduling
- Post-mortems that happen once and fade

In Dianjing, these become **retrievable, versioned, agent-addressable memory**:

```
Agent decision point
  → Query: "how do we handle rain scene lighting?"
    → Studio Memory returns: 3 prior cases, 2 with good outcomes
    → Skill Pack returns: water reflection heuristics, wet-surface palette
  → Agent executes with studio context, not zero-shot
```

This is the layer that makes Dianjing a **studio** rather than a **generator farm**.

---

## Module dependency graph

```
                ┌──────────┐
                │  SPINE   │ ← always first
                └────┬─────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   ┌─────────┐ ┌─────────┐ ┌──────────┐
   │ MODULE 1│ │ MODULE 2│ │ MODULE C │ ← C can start early (docs, skills)
   │ 编剧    │ │ 制作    │ │ 培训知识 │    feeds into 1 & 2 over time
   └────┬────┘ └────┬────┘ └──────────┘
        │            │
        └─────┬──────┘
              │
    ┌─────────┴─────────┐
    ▼                   ▼
┌────────┐        ┌──────────┐
│MODULE A│        │ MODULE B │ ← late-stage; depend on production maturity
│前期    │        │ 后期运营  │
└────────┘        └──────────┘
```

**Build order recommendation:**
1. **Spine** (M0) — data model + artifact registry
2. **Module 1 + Module 2** (parallel, with M1 slightly ahead)
3. **Module C** (seed early, grow over time)
4. **Module A** and **Module B** (when production loop is stable)

---

## Open design questions (to discuss now)

1. **Agent granularity**: One agent per role, or one agent per sub-role? (e.g. one "Art Agent" that can do character + BG + color, vs three specialized agents?)
2. **Human gates**: Which handoffs require human approval before the next agent picks up? Or is the system fully autonomous with retake as the primary human interface?
3. **Module C bootstrapping**: Does the knowledge system start empty and learn from retakes, or do we seed it with curated methodology / reference cases?
4. **Module A integration**: Pre-pro research feeding directly into Module 1? Or is Module A a separate "project genesis" phase before M1 starts?
5. **Chinese-first or bilingual agent prompts?** Does the agent prompt system use Chinese (matching domestic production workflows) or English (wider model compatibility)?
6. **M1→M2 handoff format**: What exact data object passes from script to production? A standard screenplay format? A custom structured representation?

---

## Naming conventions (agent identifiers)

| Pattern | Example |
|---------|---------|
| Role agents | `dj-script-writer`, `dj-layout`, `dj-motion-check` |
| Review agents | `dj-critic-script`, `dj-critic-performance` |
| Infrastructure | `dj-spine`, `dj-note-bus`, `dj-memory` |

All agent IDs carry the `dj-` prefix (from **D**ian**j**ing).

---

*This document is a living spec. Architecture decisions are tracked here with dates and rationale.*
