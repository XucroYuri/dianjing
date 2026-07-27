# Module Boundaries

> **Dianjing is a collective Agent Plugin framework, not a monolithic application.**
>
> Every module maps to a real-world entity: an independent studio, a freelance expert, a specialist company.  
> They coexist in one framework for integration and coordination — not because they can't stand alone.

---

## Framework Philosophy

### Core proposition

```
Dianjing ≠ animation software
Dianjing = Agent coordination framework for the animation industry collective
```

In the real industry:
- Screenwriting is done by independent writing studios
- Art direction is done by design companies
- Animation is done by outsourced production teams
- Voice work is done by sound production companies
- Operations is done by distribution/MCN teams

Every Dianjing module maps to one of these **independently viable industry units**. They share a framework not out of technical necessity, but because:

1. **Shared data contracts** reduce integration cost
2. **Coordination protocols** let independent modules collaborate like a real studio
3. **A single human interface** orchestrates all modules from one place

### Three usage modes

| Mode | Description | Use case |
|------|-------------|----------|
| **Single-module** | Load one module only (e.g. Scriptwriting) | You just need AI-assisted scriptwriting |
| **Partial stack** | Load 2–3 modules (e.g. Script + Art + Voice) | You need AI for motion comic pre-production |
| **Full stack** | Load all modules | You want to run a complete AIGC animation studio as one person |

### Development model

```
dianjing/
├── modules/
│   ├── scriptwriting/     ← independent worktree, independent development
│   ├── art-direction/     ← independent worktree, independent development
│   ├── animation/         ← independent worktree, independent development
│   ├── voice/             ← independent worktree, independent development
│   ├── editing/           ← independent worktree, independent development
│   ├── operations/        ← independent worktree, independent development
│   └── training/          ← independent worktree, independent development
├── spine/                 ← coordination protocol + shared data contracts (common language)
└── studio/                ← integration entry point (human interface)
```

Each module:
- Has its own `skills/`, tests, and version number
- Depends ONLY on data contracts defined in `spine/` (not on other modules' code)
- Can run, release, and be replaced independently

---

## Module Definitions (7 independent modules)

### Module 0 — Studio Spine (non-optional)

**Position:** Coordination protocol + shared data contracts. Not a module — the common infrastructure for all modules.

| Sub-component | Responsibility |
|---------------|----------------|
| **Data Contracts** | Schema definitions for all inter-module data objects (script format, settei format, shot format, notes format) |
| **Coordination Protocol** | Module discovery, request/response patterns, status reporting |
| **Artifact Registry** | Versioned artifact storage and retrieval |
| **Human Interface** | CLI / API — the single entry point for orchestrating all modules |

**Note:** The Spine contains zero Agent logic. It is protocol and infrastructure only.

---

### Module 1 — Scriptwriting

**Real-world analogue:** Independent screenwriting studio / script doctor

**Position:** AIGC-native story development. AI generates; human selects and polishes. Not manual word-by-word writing.

**Scope:**

| DOES | DOES NOT |
|------|----------|
| Generate full screenplay from logline/outline | Specify shot angles or draw storyboards |
| Generate character briefs and world-building | Design character visuals (that's Art) |
| Scene breakdown and dialogue generation | Cast voice actors |
| Self-check script logic and continuity | Replace human writer's taste decisions |

**Input:** Creative intent (logline / outline / character relationships / world description / reference works)  
**Output:** Formatted screenplay + character briefs + world brief (per Spine Script Contract)  
**Can run standalone:** ✅ Yes. Feed it creative intent; it outputs a script file. No other module needed.

---

### Module 2 — Art Direction

**Real-world analogue:** Design studio / character designer / environment designer / color designer

**Position:** AI-generation-driven visual development. From text descriptions to batch-generated, curated visual assets.

**Scope:**

| DOES | DOES NOT |
|------|----------|
| Generate character design sheets (multi-angle, multi-expression, multi-costume) | Write character bios (that's Scriptwriting) |
| Generate scene/background designs | Animate (that's Animation) |
| Define color scripts and scene palettes | Do voice work |
| Generate props and effects designs | Do final compositing |
| Collect and manage style references | |

**Input:** Character briefs + world brief from script + style references  
**Output:** Settei (per Spine Art Contract) + background images + color palettes  
**Can run standalone:** ✅ Yes. Given text descriptions, it generates visual assets.

---

### Module 3 — Animation

**Real-world analogue:** Animation production company / outsourced animation team

**Position:** AIGC-native frame generation. The core paradigm shifts from "frame-by-frame hand-drawing/rigging" to "AI batch generation → human curation → targeted refinement" — closer to motion comic (动态漫画 / 漫剧) production.

**Scope:**

| DOES | DOES NOT |
|------|----------|
| Generate character-in-scene frames from script + settei | Design character appearances (that's Art) |
| Generate frame sequences (basic motion) | Do frame-by-frame traditional animation QC |
| Add camera movement (pan, zoom, simple effects) | Write scripts |
| Self-check frame quality (consistency, coherence) | Do final editing (that's Editing) |

**Input:** Script + settei + scene/shot descriptions (per Spine Script Contract and Art Contract)  
**Output:** Frame sequences (per Spine Animation Contract) + basic camera motion data  
**Can run standalone:** Partially. Given static settei and action descriptions, generates frame sequences. Full pipeline needs Scriptwriting or Art module output.

**Production paradigm (AIGC-native):**

```
Traditional:  Keys → Inbetweens → Motion Check → Model Fix → Color → Composite (linear, frame-by-frame)
AIGC/Motion Comic:  AI batch-generate frames → Human curates best → Targeted refinements → Add camera movement (parallel, iterative)
```

This module's core work is NOT "draw inbetween frames." It is:
1. Batch-generate frame variants
2. Curate the best frames
3. Targeted regeneration of unsatisfactory areas
4. Add limited motion effects to static frames (micro-motion, camera movement)

---

### Module 4 — Voice & Sound

**Real-world analogue:** Sound production company / voice acting studio

**Position:** AI voice generation + SFX/BGM production as an independent sound module.

**Scope:**

| DOES | DOES NOT |
|------|----------|
| Generate character dialogue (multi-character, multi-emotion) | Define character voice profiles (that's Scriptwriting) |
| Generate sound effects (ambient, action, effects) | Produce visuals |
| Generate/match background music | Do final audio mastering (extensible) |
| Lip sync (if needed) | |

**Input:** Script dialogue + character voice briefs + scene emotion annotations  
**Output:** Audio asset package (per Spine Audio Contract) + timing alignment data  
**Can run standalone:** ✅ Yes. Given dialogue text and voice descriptions, generates audio.

---

### Module 5 — Editing & Assembly

**Real-world analogue:** Post-production company / editing studio

**Position:** AI-assisted post-production system that assembles frame sequences, audio, and camera motion data into playable video.

**Scope:**

| DOES | DOES NOT |
|------|----------|
| Assemble frames + audio per script order | Generate new visual content |
| Pacing adjustments (speed, pauses, rhythm) | Write scripts |
| Add transitions, subtitles, simple effects | Do complex VFX |
| Export final video (multi-format) | |

**Input:** Frame sequences + audio assets + timing alignment data  
**Output:** Playable video file (per Spine Output Contract)  
**Can run standalone:** Partially. Given materials, can edit. Full pipeline needs upstream module output.

---

### Module 6 — Operations

**Real-world analogue:** Distribution company / MCN / fan community team

**Position:** Content publishing, multi-platform distribution, audience analytics, fan community management.

**Scope:**

| DOES | DOES NOT |
|------|----------|
| Multi-platform format adaptation & publishing | Produce content |
| Title/thumbnail/description generation | |
| View analytics & reporting | |
| Fan comment management & interaction | |

**Can run standalone:** ✅ Yes. Given video content, can operate and distribute.

---

### Module 7 — Training & Knowledge

**Real-world analogue:** Animation school / industry knowledge base / internal training system

**Position:** Meta-module. Provides retrievable professional skill packs, industry case libraries, and methodology knowledge bases for all Agent roles. It doesn't produce content — it makes the content-producing Agents stronger over time.

**Can run standalone:** ✅ Yes. As an independent knowledge system, usable by humans for learning or by Agents for retrieval.

---

## Inter-Module Relationships

```
                    ┌─────────────────────────┐
                    │      STUDIO SPINE       │
                    │  Coordination Protocol  │
                    │  Data Contracts         │
                    │  Artifact Registry      │
                    │  Human Interface        │
                    └───────────┬─────────────┘
                                │
        ┌───────┬───────┬───────┼───────┬───────┬───────┐
        │       │       │       │       │       │       │
        ▼       ▼       ▼       ▼       ▼       ▼       ▼
    ┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐┌──────┐
    │Script││ Art  ││ Anim ││Voice ││ Edit ││  Ops ││Train │
    │  M1  ││  M2  ││  M3  ││  M4  ││  M5  ││  M6  ││  M7  │
    └──────┘└──────┘└──────┘└──────┘└──────┘└──────┘└──────┘
        │       │       │       │       │       │       │
        └───────┴───────┴───────┴───────┴───────┴───────┘
                            │
                   All independently runnable
               Coordinate via Spine data contracts
```

**Rules:**
1. Modules **never call each other's code directly** — only exchange information through Spine-defined data contracts
2. Any module can be **replaced by a third-party implementation** — as long as it honors the same data contracts
3. A module can be a **human**, an **Agent**, or a **human+Agent hybrid** — the Spine doesn't distinguish
4. The Training module (M7) can inject knowledge into any other module — it's a consumer of all, a dependency of none

---

## AIGC-Native Production Paradigm

### Fundamental differences from traditional animation

| Dimension | Traditional Animation | Dianjing AIGC-Native |
|-----------|----------------------|----------------------|
| **Production method** | Frame-by-frame drawing/rigging, linear pipeline | AI batch generation, parallel iteration, human curation |
| **Labor input** | Every frame needs a skilled operator | AI handles 90%+ of generation; human selects and refines |
| **Quality barrier** | Years of professional training | Prompt engineering + taste |
| **Iteration speed** | Changing one frame may affect dozens around it | Targeted regeneration of specific areas; rest unaffected |
| **Cost structure** | Human time = primary cost | Compute + tokens = primary cost |
| **Style consistency** | Depends on settei + animation director's unified hand | Depends on settei embeddings + consistency checkpoints |
| **Reference paradigm** | Traditional animated films/series | **AI-generated motion comics / dynamic comics (漫剧)** |

### Motion Comic Paradigm (reference model)

Motion comics (动态漫画 / 漫剧) are the core reference paradigm for Dianjing:

```
Production flow:
1. Script → AI generates (batch scene descriptions + dialogue)
2. Characters → AI generates multi-angle design sheets (locked as settei)
3. Frames → AI batch-generates scene frames (5–10 variants per scene, human curates)
4. Motion → Add micro-motion to static frames (slow camera pan/zoom, subtle character movement)
5. Voice → AI generates dialogue + SFX + BGM
6. Editing → Assemble frames + audio + subtitles → output video
7. Operations → Multi-platform distribution + analytics

Key characteristics:
- Doesn't need frame-by-frame animation quality
- Doesn't need strict 24fps
- Doesn't need full inbetween frames
- Fast, high-volume, supports weekly/daily release cadence
- One person (or tiny team) can complete the entire pipeline
```

This paradigm is already proven in the industry (domestic Chinese motion comic platforms produce thousands of episodes annually). Dianjing's job is to **agent-ize this workflow** — one person operating one Agent system to run the full pipeline.

---

## Human Operator's Role

```
Human ≠ manual laborer (doesn't draw, write, or edit from scratch)
Human = Director + Producer + taste arbiter

Concrete operations:
1. Input creative intent (logline / references / style direction)
2. Agents batch-generate candidate options
3. Human selects, annotates, directs targeted modifications
4. Repeat steps 2–3 until satisfied
5. Agents automatically assemble and output
6. Human final review
```

**Intervention granularity:**
- **Global intervention** — project-level style, pacing, quality standards
- **Local intervention** — specific shot dissatisfaction, character expression correction
- **No intervention** — Agent-automated segments; human only confirms

---

## Development Priority

| Priority | Module | Rationale |
|----------|--------|-----------|
| **P0 (immediate)** | Spine data contracts | Without contracts, modules can't develop independently |
| **P0 (immediate)** | Module 1 — Scriptwriting | Pipeline entry point; without scripts, nothing downstream runs |
| **P1 (near-term)** | Module 2 — Art | With script + settei, frames have a foundation |
| **P1 (near-term)** | Module 3 — Animation | Core generation module; key to AIGC motion comic paradigm |
| **P2 (mid-term)** | Module 4 — Voice | Can validate pipeline with silent version first |
| **P2 (mid-term)** | Module 5 — Editing | Assembly and output |
| **P3 (later)** | Module 6 — Operations | Distribution after content exists |
| **Ongoing** | Module 7 — Training | Accumulates knowledge alongside all module development |

---

## Version

| Version | Date | Change |
|---------|------|--------|
| 0.2.0 | 2026-07-27 | Refactored as plugin-based module boundary document; defined AIGC-native paradigm; introduced motion comic reference model |
| 0.1.0 | 2026-07-27 | Initial architecture (traditional animation pipeline model) |
