# Spine Data Contracts

> **Spine is the common language of all Dianjing modules.**
>
> Modules never call each other's code directly. They exchange information through Spine-defined JSON data contracts.  
> Any implementation — human, Agent, or third-party — can plug into the Dianjing pipeline by honoring these contracts.

---

## Contract Overview

| Contract | File | Producer(s) | Consumer(s) |
|----------|------|-------------|-------------|
| **Project** | `project.schema.json` | Human / Spine | All modules |
| **Script** | `script.schema.json` | Module 1 (Scriptwriting) | M2 (Art), M3 (Animation), M4 (Voice) |
| **Art** | `art.schema.json` | Module 2 (Art Direction) | M3 (Animation), M5 (Editing) |
| **Animation** | `animation.schema.json` | Module 3 (Animation) | M5 (Editing) |
| **Notes** | `notes.schema.json` | Any module | Any module |

Data flow:

```
Project ──────────────────────────────────────► (all modules)

Script ──────────► Art ──────────► Animation ──────────► (Editing → Output)
   │                                                    ▲
   └──────────────────► Voice ──────────────────────────┘

Notes ◄──────────► (any module ↔ any module)
```

---

## Project Contract

**Purpose:** Project metadata. Entry context for all modules.

**Key fields:**

| Field | Type | Notes |
|-------|------|-------|
| `project_id` | string | Unique identifier. Reference anchor for all downstream contracts. |
| `title` | string | Project title. |
| `language` | enum | Production language: `zh-CN`, `en`, or `zh-CN+en`. |
| `format` | object | Output spec: type (motion-comic / short / episode), duration, aspect ratio, resolution. |
| `genre` / `tone` | array | Genre tags and tonal keywords for Agent generation context. |
| `style_references` | array | Visual/tonal references (image links, text descriptions, URLs). |

**Design note:** `format.type: "motion-comic"` signals downstream modules to use the motion comic paradigm (fewer frames, micro-motion focus).

---

## Script Contract

**Purpose:** Screenplay and story data. Delivered from Scriptwriting to Art, Animation, and Voice modules.

**Core structure:**

```
Script
├── beat_sheet          → Three-act beat sheet (story skeleton)
│   └── acts[]
│       └── beats[]
├── characters[]        → Character definitions (consumed by all downstream)
│   ├── voice_profile   → Consumed by Voice module
│   ├── physical_description → Input for Art module generation
│   └── relationships[]
├── world               → World-building spec
│   └── locations[]     → Scene definitions + visual anchors
└── scenes[]            → Scene sequence
    └── content         → Script body (formatted element sequence)
```

**Key design decisions:**

1. **Dual character definition** — `voice_profile` (for Voice Agent) and `physical_description` (as generation prompt for Art Agent, not the final design).

2. **Flexible content format** — `content.format` can be `screenplay` or `motion-comic-panel`. Each element typed (action / dialogue / parenthetical / shot_note / panel_description).

3. **Hero scene markers** — `is_hero_scene: true` signals downstream to allocate more generation resources.

4. **AIGC traceability** — `generation_metadata` records generating Agent, model, and human curation info.

---

## Art Contract (Settei)

**Purpose:** Visual design assets. Delivered from Art Direction to Animation and Editing.

**Core structure:**

```
Art
├── characters[]        → Character design sheets (settei)
│   └── design_sheet
│       ├── turnarounds[]    → Multi-angle views
│       ├── expressions[]    → Expression sheets (emotion × intensity)
│       ├── costume_variants[]→ Scene-bound costume variants
│       ├── color_palette    → Per-character palette (for consistency checks)
│       └── proportion_guide
├── environments[]      → Background designs
├── props[]             → Prop designs
└── color_script        → Color script (scene → palette mapping)
```

**Key design decisions:**

1. **Variant management (AIGC core)** — Every image carries `variants[]` listing all generated options. `is_human_selected` marks the chosen one. `rejected_reason` feeds training data to Module 7.

2. **Costume-to-scene binding** — `costume_variants[].scene_ids` maps outfits to specific scenes, enabling automatic costume switching during frame generation.

3. **Color script** — `scene_palettes` provides dominant colors per scene. `global_palette` defines project-wide color constants (shadows, highlights, mood mappings).

4. **Consistency checkpoint** — `consistency_checkpoint` references the model checkpoint or seed used for style stability across the project.

---

## Animation Contract

**Purpose:** Frame sequences and motion data. Delivered from Animation to Editing.

**Core structure:**

```
Animation
├── production_mode     → Quality mode
│   ├── "motion-comic"  → Default: few static frames + micro-motion
│   ├── "on-twos"
│   └── "on-ones"
├── shots[]             → Shot sequence
│   ├── frames[]        → Frame sequence (motion-comic: 1–8 frames/shot)
│   │   ├── variants[]  → Per-frame generation variants + human selection
│   │   ├── dialogue_in_frame → Lip-sync / subtitle alignment data
│   │   └── consistency_score → Auto-checked settei adherence
│   ├── camera_motion   → Camera movement (pan, zoom, Ken Burns, parallax)
│   └── overlay_effects → Simple visual effects (vignette, grain, speed lines)
└── global_style        → Post-production presets (color grading, transitions)
```

**Key design decisions:**

1. **Motion comic as core paradigm** — `production_mode: "motion-comic"` uses 1–8 frames per shot with `camera_motion` for dynamism. No frame-by-frame burden.

2. **Batch generation + human curation** — `variants_per_frame` controls batch size (default 5). Human selects best; rejected variants log reasons for training feedback.

3. **Frame-bound dialogue** — `dialogue_in_frame` binds each line to a specific frame with timing offsets for subtitle alignment.

4. **Auto consistency checking** — `consistency_score` is auto-computed. Below threshold = auto-flagged `retake` for human review.

5. **Lean VFX** — `overlay_effects` provides vignette, grain, speed lines — no complex VFX pipeline needed for motion comic volumes.

---

## Notes Contract

**Purpose:** Review notes and retake requests. The QA language exchanged between modules.

**Key fields:**

| Field | Notes |
|-------|-------|
| `target` | What this note is about (project / script-scene / art-character / animation-shot / etc.) |
| `severity` | `critical` (blocks downstream), `major`, `minor`, `suggestion` |
| `category` | Error classification: continuity, model-deviation, color-mismatch, timing, etc. |
| `status` | `open` → `in-progress` → `resolved` / `wont-fix` |
| `thread` | Discussion thread (auditable conversation record) |

---

## Version Policy

```
MAJOR.MINOR.PATCH

MAJOR — Breaking: old consumers can't read the new schema
MINOR — New optional fields added; old consumers still work
PATCH — Doc fix, example update, field description clarification
```

Current versions (2026-07-27):

| Contract | Version |
|----------|---------|
| Project | 0.1.0 |
| Script | 0.1.0 |
| Art | 0.1.0 |
| Animation | 0.1.0 |
| Notes | 0.1.0 |

---

## How to Use These Contracts (Module Developer Guide)

### If you're building Module 1 (Scriptwriting)

**Your output MUST conform to Script Contract.** Validate against `script.schema.json`.

**You DON'T need to care about:** Art Contract internals, Animation Contract camera_motion fields.

**You MUST ensure:**
- `characters[].char_id` is unique and stable — they're downstream reference anchors
- `world.locations[].loc_id` is unique and stable
- `voice_profile` is detailed enough for Voice module to perform characters
- `physical_description` is specific enough for Art module to generate designs

### If you're building Module 2 (Art Direction)

**Your input is Script Contract. Your output MUST conform to Art Contract.**

**You MUST consume:**
- `Script.characters[].physical_description` → generate character designs
- `Script.world.locations[]` → generate backgrounds
- `Script.scenes[]` → build color script

**You MUST ensure:**
- Each character's `char_id` matches Script Contract
- Every image carries `variants[]` and `is_human_selected` — AIGC workflow core
- `color_script.scene_palettes` covers all scenes

### If you're building Module 3 (Animation)

**Your input is Script Contract + Art Contract. Your output MUST conform to Animation Contract.**

**You MUST consume:**
- `Script.scenes[]` → know what to generate
- `Art.characters[].design_sheet` → consistency constraints
- `Art.environments[].backgrounds[]` → scene backgrounds
- `Art.color_script` → per-scene palettes

**You MUST ensure:**
- Each shot's `scene_number` maps to the correct Script scene
- Every frame (in `motion-comic` mode) carries `variants[]` + `is_human_selected`
- `camera_motion` is clearly defined and executable
- Frame `dialogue_in_frame` aligns with Script dialogue
