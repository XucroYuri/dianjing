# Development Plan

> **Version:** 0.3.0  
> **Created:** 2026-07-27  
> **Status:** In discussion

---

## Core Insight: Why the Training Module is P0

### Traditional approach

```
Build module Agent Skills → Add training docs later
Problem: Skill definitions lack methodological grounding
```

### Dianjing approach

```
Build complete training system first (human beginner → AIGC animation expert)
→ Training system's knowledge structure naturally becomes Agent Skill definitions
→ Humans and Agents use the same knowledge base, validating each other
```

### Analogy

```
Traditional animation studio:
  New hire → shadow a senior → learn by doing → 3 years to independence
  Knowledge lives in the senior's head, not replicable

Dianjing Training Module:
  New hire → structured training track → systematic knowledge base → assessable proficiency levels
  Same knowledge base is used for:
    - Training human AIGC animation practitioners
    - Defining Agent Skills
    - Building Studio Memory and Methodology KB (Module C long-term accumulation)
```

### Why the training module must come first

| Reason | Detail |
|--------|--------|
| **Methodological foundation** | If you don't know how to teach someone to be a good AIGC scriptwriter, you can't define a good Scriptwriting Agent Skill. A Skill is essentially an executable training manual |
| **Verifiability** | A training system's quality can be verified by whether a human novice can produce quality work after completing it. Agent Skills have no equally direct verification standard |
| **Knowledge reuse** | Scriptwriting training track = source material for Scriptwriting Agent Skill. Art track = source for Art Agent Skill. Build once, dual output |
| **Long-term value** | Dianjing's vision is "one person runs a complete AIGC animation company." That person also needs training. The Training Module directly serves this vision |
| **Ecosystem value** | An open-source AIGC animation training system attracts community, cultivates talent, and builds Dianjing's brand and moat |

---

## Development Phase Reprioritization

Old plan: P0 Spine → M1 Scriptwriting → M2 Art → …, training was ongoing.

**New plan:**

```
Phase 0 — Infrastructure (DONE)
  ✅ Project identity, brand, philosophy, module boundaries
  ✅ Spine data contracts (Script, Art, Animation, Notes)
  ✅ Development discipline (DEV-DISCIPLINE)

Phase 1 — Training Module Design & Development (P0 · CURRENT)
  🔲 Training track definitions (L0→L5 proficiency model per role)
  🔲 Methodology knowledge base structure design
  🔲 Training track × 1 (Scriptwriting) as pilot — discuss → design → validate
  🔲 Training track × 2 (Art) follows
  🔲 Training track × 3 (Animation / Motion Comic)
  🔲 Training track × 4 (Voice)
  🔲 Training track × 5 (Editing)
  🔲 Training track × 6 (Operations)
  🔲 Case library and assessment system

Phase 2 — Agent Skill Derivation (P1)
  🔲 Derive Scriptwriting Agent Skill from training track
  🔲 Derive Art Agent Skill from training track
  🔲 …

Phase 3 — Module Implementation (P2)
  🔲 Module 1 (Scriptwriting) implementation
  🔲 Module 2 (Art) implementation
  🔲 …

Phase 4 — Integration & Expansion (P3)
  🔲 Full-stack integration testing
  🔲 Module A (Pre-production), Module B (Post-production Operations)
```

---

## Module 7 — Training Module Design Outline

### Core philosophy

```
Trainee: a complete newcomer to AIGC animation
Goal: able to independently complete all work for that role on a motion comic production line
Product: a structured knowledge system usable for self-study, teaching others, and defining Agents
```

### Training Tracks

Each module role maps to one training track. Each track progresses from L0 to L5:

| Level | Name | Description | Maps to Agent capability |
|-------|------|-------------|--------------------------|
| **L0** | Concept intro | Understands what this role does, basic terminology | "Role positioning" section in Agent Skill |
| **L1** | Basic operations | Can complete single simple task with guidance | Agent single-step execution |
| **L2** | Independent work | Can independently complete standard tasks without guidance | Agent independent task capability |
| **L3** | Efficient output | Can batch-produce complex tasks efficiently, has self-check ability | Agent batch capability + self-check |
| **L4** | Quality control | Can establish quality standards, guide and review others | Agent reviewer/motion-checker capability |
| **L5** | Methodology output | Can extract and articulate methodology, can train newcomers | Agent knowledge output (feeds back to Module C) |

### Seven training tracks

| # | Track | Module | Core capability |
|---|-------|--------|-----------------|
| 1 | AIGC Scriptwriting | Module 1 | AIGC creation from logline to script |
| 2 | AIGC Art Design | Module 2 | AI-assisted character/environment/color design |
| 3 | AIGC Motion Comic Production | Module 3 | AI batch frame generation + motion |
| 4 | AIGC Voice Production | Module 4 | AI voice/SFX/BGM generation |
| 5 | AIGC Editing & Assembly | Module 5 | AI-assisted frame+audio assembly |
| 6 | AIGC Content Operations | Module 6 | AI-assisted distribution/analytics/community |
| 7 | AIGC Production Management | Cross-module | Project planning, resource coordination, QC |

### Standard training track structure

```
{role}-training/
├── README.md                      # Track overview, goals, target audience
├── l0-fundamentals/
│   ├── 01-what-is-this-role.md    # What this role does
│   ├── 02-key-terminology.md      # Core terminology (bilingual)
│   └── 03-the-big-picture.md      # Position in the pipeline
├── l1-basics/
│   ├── 01-first-task.md           # Complete first task (step-by-step)
│   ├── 02-common-patterns.md      # Common patterns and formulas
│   └── 03-exercise-{n}.md         # Exercise + answer key
├── l2-independent/
│   ├── 01-standard-workflow.md    # Standard workflow
│   ├── 02-quality-checklist.md    # Self-check checklist
│   └── 03-case-study-{n}.md       # Case study
├── l3-efficient/
│   ├── 01-batch-production.md     # Batch production techniques
│   ├── 02-prompt-engineering.md   # Advanced prompt engineering
│   └── 03-troubleshooting.md      # Common issues and fixes
├── l4-quality/
│   ├── 01-quality-criteria.md     # Quality criteria definition
│   ├── 02-review-methodology.md   # Review methodology
│   └── 03-mentoring-guide.md      # How to mentor others
├── l5-methodology/
│   ├── 01-principles-extraction.md # Methodology extraction
│   ├── 02-training-others.md       # How to train newcomers
│   └── 03-continuous-improvement.md # Continuous improvement
├── heuristics/
│   └── decision-rules.md           # Heuristic decision rules (Agent-consumable)
├── examples/
│   ├── good/                       # Quality examples (annotated)
│   └── bad/                        # Counter-examples (with error analysis)
├── glossary.md                     # Role-specific terminology
└── skill-map.md                    # Training track → Agent Skill mapping
```

### Shared Knowledge Base

All training tracks share a central knowledge base:

```
knowledge-base/
├── methodology/
│   ├── prompt-engineering/         # Universal prompt engineering methodology
│   ├── style-consistency/          # Style consistency control methods
│   ├── batch-generation/           # Batch generation strategies
│   └── quality-assurance/          # AIGC QA methods
├── cases/
│   └── annotated-examples/         # Annotated complete project cases
├── studio-standards/
│   ├── dianjing-style-guide.md     # Dianjing studio style guide
│   └── production-checklist.md     # Cross-role production checklist
├── glossary/
│   └── master-glossary.md          # Master glossary (bilingual)
└── faq/
    └── per-role-faqs/              # Per-role FAQs
```

---

## First Pilot: Scriptwriting Training Track

### Why scriptwriting goes first

1. **Pipeline entry** — no script = no input for any downstream module
2. **Relatively independent** — scriptwriting doesn't need much from other modules
3. **Lowest validation cost** — "can a novice write a qualifying script after training" is the easiest to verify
4. **Highly structurable knowledge** — scriptwriting methodology (beats, characters, scenes, dialogue) already has mature frameworks

### Pilot objectives

| Objective | Validation standard |
|-----------|---------------------|
| Training system usability | A zero-baseline tester, after completing L0→L3 training, can independently produce a qualifying script per Script Contract |
| Knowledge structure correctness | Training track content smoothly maps to Agent Skill definitions |
| Bilingual parallelism feasibility | Chinese and English training tracks are truly independently optimized |
| Template-ability for future tracks | Scriptwriting track structure can be directly reused for Art/Animation tracks |

### Pilot steps

```
Step 1: Discuss scriptwriting track L0→L5 proficiency model and content outline (CURRENT STEP)
Step 2: Complete L0 (concept intro) in both Chinese and English
Step 3: Complete L1→L3 (basics → efficient output) core content
Step 4: Select a real test case (e.g. "The Last Teahouse"), have a human tester go through it
Step 5: Iterate training content based on test results
Step 6: Derive Scriptwriting Agent Skill from training content (zh-CN + en)
Step 7: Summarize pilot learnings, create "training track development template"
Step 8: Launch second track (Art Design Training)
```

---

## Discussion Entry Points

Before any implementation, let's discuss:

### Q1 — Source of training content

Where does the training knowledge come from?

- **A.** Our own methodological output (write from scratch)
- **B.** Collect and organize existing industry knowledge (public AIGC tutorials, traditional animation textbooks)
- **C.** Hybrid: organize existing knowledge as seed material, then gradually inject studio-specific methodology

My inclination is **C**. Pure A is too slow and insular. Pure B has no Dianjing unique value.

### Q2 — Training content granularity

How much content per training track?

Using scriptwriting as an example, L0→L5 might contain:
- ~15–25 markdown files (500–1500 words each)
- 3–5 case studies
- 5–10 exercises
- 1 glossary

Is this granularity appropriate? Too much = "build training module first" becomes a marathon. Too little = insufficient depth for Agent Skills.

### Q3 — Training track validation mechanism

How to verify a training track "actually works"?

Options:
- **Self-assessment:** We go through it ourselves, if it feels useful, it passes
- **External testing:** Find a real novice, see if they can learn and produce
- **Agent-first:** Skip human validation, define Agent Skill directly from training content, evaluate Agent output quality

My inclination: **self-assessment + external testing (at least 1 real tester) for the pilot phase.**

### Q4 — Knowledge base vs training track relationship

Are universal methodologies (e.g. Prompt Engineering) in `knowledge-base/` standalone documents, or embedded in each training track?

Options:
- **Standalone + reference:** Knowledge base holds universal methodology, tracks reference via links
- **Fully embedded:** Each track contains everything it needs, no external knowledge base dependency

My inclination: **standalone + reference.** But L0-L2 critical knowledge can be embedded (beginners shouldn't need cross-file jumping).

### Q5 — Sync mechanism with Agent Skills

When training track content updates, how does the corresponding Agent Skill sync?

This is an ongoing maintenance concern. Proposed mechanism:
- Training track is the "source"
- Agent Skill is "derived"
- On each training track update, check whether Agent Skill needs sync
- Record mappings in each track's `skill-map.md`

---

## Next Steps

Please give your leanings on Q1–Q5 above, then we enter the scriptwriting training track's concrete content design.
