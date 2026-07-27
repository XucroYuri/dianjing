# AIGC Scriptwriting Training Track · Content Outline

> **Status:** 🔵 Outline design phase  
> **Version:** 0.1.0-draft  
> **Target audience:** Zero-baseline newcomers to AIGC animation scriptwriting  
> **Goal:** After completing L0→L3, independently produce a qualifying script per Script Contract

---

## Track Overview

```
L0 Concept Intro    （2-4 hours）   Understand what "AIGC scriptwriting" is
L1 Basic Operations （1-2 days）    Complete first task with AI assistance
L2 Independent Work （3-5 days）    Independently produce a standard script
L3 Efficient Output （1-2 weeks）   Batch production + self-check
L4 Quality Control  （ongoing）     Standards, review, mentoring
L5 Methodology      （ongoing）     Extraction, training, knowledge contribution
```

---

## L0 — Concept Intro

**Objective:** Understand the role, core concepts, and pipeline position of AIGC scriptwriting within Dianjing.

| # | File | Content | ~Words |
|---|------|---------|--------|
| 01 | `what-is-aigc-scriptwriting.md` | What is AIGC scriptwriting? Differences from traditional screenwriting. AI is a tool, not a replacement — the human owns intent, structure, and taste | ~800 |
| 02 | `key-terminology.md` | Core terminology (bilingual): beat, character arc, Want vs Need, scene purpose, subtext, formatted screenplay, Script Contract | ~1000 |
| 03 | `pipeline-position.md` | Position in the Dianjing pipeline. What you receive (human creative intent). Where your output goes (Art, Animation, Voice modules). How downstream modules consume your script | ~600 |
| 04 | `tools-overview.md` | AI tool overview: LLM basics, what a prompt is, why good prompts need structure | ~700 |

**Exercises:**
- Read a complete Script Contract example (e.g. `spine/examples/script-example.json`), annotating every section you recognize
- In your own words, explain three key differences between AIGC scriptwriting and traditional screenwriting

**Exit criteria:**
- Can articulate the core responsibilities of an AIGC scriptwriter
- Can explain the major components of a Script Contract
- Can define 5 key terms in your own words

---

## L1 — Basic Operations

**Objective:** With AI assistance, complete the smallest operable unit of scriptwriting work.

| # | File | Content | ~Words |
|---|------|---------|--------|
| 01 | `first-task-logline-to-beats.md` | First task: from logline to beat sheet. Step-by-step tutorial — how to describe your story intent to AI, how to interpret the returned beat sheet, how to judge if a beat sheet is adequate | ~1200 |
| 02 | `first-task-beats-to-scene.md` | From beat to first scene. How to expand a beat into a complete scene: scene heading, action lines, dialogue. Format conventions in detail | ~1000 |
| 03 | `common-patterns.md` | Common AI-assisted scriptwriting patterns: three-act structure template, character creation template, dialogue generation patterns. When to use templates, when to break them | ~900 |
| 04 | `understanding-ai-output.md` | How to judge AI-generated script quality: recognizing common issues (uniform character voices, purposeless scenes, expository dialogue) | ~800 |

**Exercises:**
- Exercise 1: Given logline "An old man waits in the last teahouse of a demolition zone for someone who will never come," generate a beat sheet with AI and annotate each beat's purpose
- Exercise 2: Take one beat from above, expand into a complete scene (scene heading, action lines, at least two dialogue exchanges)

**Exit criteria:**
- Can complete "logline → beat sheet" conversion with AI assistance
- Can expand one beat into a properly formatted scene
- Can identify at least 2 common issues in AI-generated output

---

## L2 — Independent Work

**Objective:** Independently produce a complete script without step-by-step guidance.

| # | File | Content | ~Words |
|---|------|---------|--------|
| 01 | `standard-workflow.md` | Standard AIGC scriptwriting workflow: receive intent → clarify questions → beat sheet → character briefs → world brief → scene breakdown → formatted script → self-review. AI collaboration approach and human judgment points at each step | ~1500 |
| 02 | `character-creation-methodology.md` | Character creation methodology: defining Want vs Need, designing voice profiles (making characters "sound different"), designing character arcs. Includes 3 character creation templates | ~1200 |
| 03 | `scene-structure.md` | Scene essence: every scene must have an irreplaceable purpose. Conflict types (internal/interpersonal/external/setup/resolution). Emotional arc design | ~1000 |
| 04 | `dialogue-writing.md` | Core dialogue principles: subtext > surface text. Voice differentiation across characters. Rhythm and pauses in dialogue. AI-assisted dialogue techniques | ~1200 |
| 05 | `self-review-checklist.md` | Pre-submission self-review checklist (14 items): does every scene have a purpose? Are character voices distinct? Are world rules violated? Can subtext be read from dialogue? Are all Script Contract required fields satisfied? | ~800 |

**Case studies:**
- Case 1 (positive): A qualifying script with paragraph-by-paragraph annotation — what works and why
- Case 2 (negative): A problematic script — item-by-item error annotation with root causes

**Exercises:**
- Comprehensive exercise: given a creative intent, independently produce a complete short script (2-3 scenes, 2 characters) satisfying Script Contract schema
- Self-review: apply the 14-item checklist to your own script, marking passed items and revision items

**Exit criteria:**
- Can independently complete the full "creative intent → complete Script Contract" workflow
- Script passes all 14 items on the self-review checklist
- Dialogue between characters is audibly distinct (covering names, can tell who is speaking)

---

## L3 — Efficient Output

**Objective:** From "can complete" to "can complete efficiently at scale." Master advanced prompt engineering.

| # | File | Content | ~Words |
|---|------|---------|--------|
| 01 | `batch-production.md` | Batch production techniques: templated prompts, parameterized characters/scenes/dialogue. How to generate multiple scenes from one prompt template. Building your own prompt library | ~1200 |
| 02 | `prompt-engineering-advanced.md` | Advanced prompt engineering: character voice consistency across multi-turn generation, scene atmosphere control, emotional rhythm control. Chain-of-thought applications in scriptwriting | ~1500 |
| 03 | `style-adaptation.md` | Style adaptation: how to adapt AI for different genres (fantasy/urban/wuxia/sci-fi) and target audiences (all-ages/YA/adult). Language control for tone and pacing | ~1000 |
| 04 | `troubleshooting.md` | Common issues troubleshooting handbook: character voices converging? Scenes feeling like "checklists"? Dialogue sounding like "exposition dumps"? Beat sheets lacking tension? World rules contradicting? | ~1200 |
| 05 | `efficiency-metrics.md` | Efficiency metrics: measuring your production speed (time from intent to deliverable, revision rounds, first-pass rate). Continuous improvement methods | ~700 |

**Exercises:**
- Challenge: complete a full short script (3+ scenes, 3+ characters) within 4 hours using batch techniques and prompt templates
- Retrospective: log every revision reason and solution; build a personal troubleshooting handbook

**Exit criteria:**
- Can complete a qualifying short script within 4 hours
- Can use a prompt template library rather than writing prompts from scratch each time
- Has a personal troubleshooting handbook

---

## L4 — Quality Control

**Objective:** Establish personal quality standards. Ability to review others' (or AI's) scripts. Ability to mentor newcomers.

| # | File | Content | ~Words |
|---|------|---------|--------|
| 01 | `quality-criteria.md` | Defining "good script": story level (structure, tension, arc), character level (depth, differentiation, growth), scene level (purpose, rhythm, emotion), dialogue level (subtext, voice, cadence) | ~1500 |
| 02 | `review-methodology.md` | Review methodology: how to systematically review a script. Review hierarchy (structure → character → scene → dialogue → format). How to write useful (not hurtful) review notes | ~1200 |
| 03 | `revision-cycles.md` | Revision iteration: how to efficiently revise based on feedback. When to "accept and modify" vs "defend original choice with reasoning." Avoiding over-revision that kills the script's soul | ~1000 |
| 04 | `mentoring-guide.md` | How to mentor a scriptwriting newcomer: common beginner mistakes and corrections, how to give progressive feedback (don't flag 20 issues at once), protecting a new writer's creative confidence | ~1200 |

**Exercises:**
- Review exercise: receive a problematic script (from L2 negative case), write a structured review report
- Mentoring exercise: guide a real newcomer through L1 exercises, document discoveries during the process

**Exit criteria:**
- Can produce a structured review report (not "feels off" but "Scene X lacks purpose, suggest…")
- Can guide a newcomer through all L1 exercises

---

## L5 — Methodology Output

**Objective:** Extract reusable methodology from personal experience. Ability to train newcomers. Ability to contribute to the Dianjing knowledge base.

| # | File | Content | ~Words |
|---|------|---------|--------|
| 01 | `principles-extraction.md` | Methodology extraction: how to extract reusable patterns from a large body of completed cases. Distinguishing "one-off tricks" from "generalizable methodology" | ~1000 |
| 02 | `training-others.md` | How to design a scriptwriting training: defining training objectives, designing progressive exercises, preparing case studies, evaluating training effectiveness | ~1200 |
| 03 | `continuous-improvement.md` | Continuous improvement: building a personal knowledge base, logging lessons from every project, periodic review and update of personal methodology | ~800 |
| 04 | `contributing-to-dianjing.md` | How to contribute to the Dianjing Training Module: submitting cases, updating checklists, proposing methodology improvements, translating and maintaining bilingual versions | ~700 |

**Exercises:**
- Extraction exercise: from 5 completed scripts, extract 3 reusable methodology items and document them
- Training exercise: design and deliver a 2-hour introductory training for L0 learners

**Exit criteria:**
- Can produce at least 3 methodology documents reusable by others
- Can independently design and deliver training for newcomers

---

## Supplementary Resources

| Resource | Description |
|----------|-------------|
| `heuristics/decision-rules.md` | Heuristic decision rules — Agent-consumable "if…then…" rule set |
| `examples/good/` | Quality script case library (with paragraph annotations) |
| `examples/bad/` | Counter-example library (with error analysis) |
| `glossary.md` | Scriptwriting-specific terminology (bilingual) |
| `skill-map.md` | Training content → Agent Skill mapping table |

---

## FAQ

| Question | Answer |
|----------|--------|
| Do I need to learn traditional screenwriting first? | No. This track starts from zero, but notes where knowledge draws from traditional screenwriting theory for interested learners |
| Can I use Chinese or English? | This track provides bilingual versions. You can complete all learning in one language. Both versions are equivalent in content, independently optimized |
| How long to complete L3? | Full-time: ~2-3 weeks. Part-time: ~1-2 months |
| Are L4 and L5 required? | L0-L3 covers all skills needed to "independently produce qualifying scripts." L4-L5 is for those pursuing expertise |

---

## Agent Skill Mapping (Preview)

| Training Content | Maps to Agent Skill Section |
|------------------|---------------------------|
| L0 Concept Intro | Agent Skill "Role" + "Core Capabilities" |
| L1-L2 Workflow | Agent Skill "Workflow (strict order)" |
| L2 Self-review Checklist | Agent Skill "MUST DO" + "MUST NOT DO" |
| L3 Prompt Engineering | Agent Skill "Example Fragment" + batch mode params |
| L4 Review Methodology | Script Critic Agent Skill definition |
| heuristics/ | Agent Skill decision rules (if-then logic) |
| examples/ | Agent Skill few-shot examples |
