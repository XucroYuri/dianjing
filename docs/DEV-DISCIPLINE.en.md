# 开发纪律 · Development Discipline

> **This document is Dianjing's "memory file."**
>
> It defines the iron rules that every developer must satisfy before entering any implementation work.  
> It is not advice — it is a **precondition** for development.

---

## Why this document exists

Dianjing is a complex system with **multi-agent collaboration, multi-module parallelism, and bilingual dual-track** development. Undisciplined development leads to:

- Agent Skills hastily defined without context, becoming unmaintainable throwaways
- Chinese and English tracks drifting apart, degrading into "one original + one translation" rather than "two independently optimized tracks"
- Module boundaries blurred during development, breaking the standalone-runnable promise
- Code written before discussion is complete, then scrapped and rewritten

**This document is the persistent constraint that prevents the above.**

---

## Rule 1: Discussion First · 讨论优先

### The rule

> **No Agent Skill development may begin before the discussion is thorough, the context is complete, and the essence is reached.**

### What "thorough discussion" means

Before writing any Skill definition or implementation code, the developer must confirm **every** item below:

| # | Condition | Verification |
|---|-----------|-------------|
| 1 | The core contradiction of the problem domain is clearly articulated | Can state "what fundamental problem this module solves" in one sentence |
| 2 | Upstream and downstream data contracts are defined or at minimum discussed | If a Spine Contract exists, all schema fields are understood. If not, discuss the contract before discussing the Skill |
| 3 | The boundary between this module and others is clear | Can list "what this Skill does" and "what this Skill does NOT do" |
| 4 | Existing knowledge base (PHILOSOPHY, MODULES, Spine Contracts) has been checked for relevant constraints; they are followed | Can cite which document and which section |
| 5 | Design intent for both language tracks is aligned, but implementation paths are independent | The two language versions are not translations of each other |
| 6 | At least two different approaches have been considered, with documented rationale for the choice | Has a "Option A vs Option B" record |

### Adversarial Review

**When a developer claims "ready," an adversarial review MUST be conducted.**

The reviewer (another Agent, a human maintainer, or self-review) must ask these five questions:

```
1. "What is the fundamental problem you are solving?" — Require a one-sentence answer.
2. "Can downstream modules directly consume your output?" — Require specific field references.
3. "If only your module is loaded and no others, does it still work?" — Require standalone confirmation.
4. "What design decisions differ between the Chinese and English versions?" — Require at least one named difference.
5. "Is there a simpler approach?" — Require naming the rejected simpler approach and the reason for rejection.
```

**Review fails → Return to discussion → Code must not be written.**

### Signs of violating Rule 1

- Developer says "I think I get it" without writing any of the above confirmations
- Jumping straight to writing Skill file markdown templates with guesswork content
- Defining Agent I/O formats without discussing the Spine Contract
- Chinese and English Skill files are highly similar (translation traces)

---

## Rule 2: First Principles · 第一性原理

### The rule

> **Do not preset solutions. Do not copy existing systems. Discuss the essence of every dimension, every problem, and every approach direction first.**

### What "reaching the essence" means

Before proposing any technical solution, answer:

| Layer | Question | Requirement |
|-------|----------|-------------|
| **Why** | Why does this problem exist? What if it didn't? | Distinct from "competitors have this feature so we should too" |
| **What** | What is the minimum viable definition of this module? What can you remove before it ceases to be itself? | The irreducible core of the module |
| **How** | What is the simplest implementation that satisfies the minimum viable definition? | Reject over-engineering |
| **Trade-off** | What does each layer of complexity buy, and what does it cost? | Clear cost-benefit analysis |

### Over-engineering detection signals

Any of these signals = over-engineering:

- Design decisions starting with "just in case we need..."
- Defining P3 fields at P0 stage
- A Skill file exceeding 500 lines (responsibility is not pure)
- Introducing abstraction layers not yet consumed by any module
- "Let's do it like system X" — not starting from your own problem

### Minimum Viable Principle

```
For any feature, ask first:
  1. If we skip this feature, does the system still work?
    YES → Don't build it
    NO → Next step
  2. Can it be done with minimal fields, minimal steps, minimal assumptions?
    YES → Implement
    NO → Keep simplifying until the answer is YES
```

---

## Rule 3: Bilingual Parallelism · 双语并行

### The rule

> **Chinese and English are two independently developed, independently optimized parallel tracks. Not one original and one translation.**

### What bilingual parallelism means concretely

| Dimension | Chinese Track (zh-CN) | English Track (en) |
|-----------|----------------------|---------------------|
| **Docs** | Written with Chinese animation industry terminology, Chinese logical structure | Written with English animation industry terminology, English logical structure |
| **Agent Skills** | Chinese prompts, Chinese craft vocabulary, Chinese examples | English prompts, English craft vocabulary, English examples |
| **Terminology** | Domestic workshop slang (动检, 修型, 一拍二, 律表) | International animation terms (motion check, model fix, on twos, exposure sheet) |
| **Mental model** | Adapted to Chinese animation studio workflow thinking | Adapted to English-language animation studio workflow thinking |

### Independence verification

Both tracks' Skill files must pass these tests:

```
1. Blind test: Can a native Chinese speaker who has only read the zh-CN Skill use it independently?
2. Blind test: Can a native English speaker who has only read the en Skill use it independently?
3. Difference test: Compare the two Skills — can you identify at least 3 design decisions that differ due to language/culture/workflow differences?

All 3 must pass.
```

### Race mechanism (赛马)

Bilingual parallelism is also an A/B race mechanism:

- The same problem may evolve different solutions in each language track
- When both tracks mature, compare and merge the best of each
- Merge principle: take each track's strongest elements, never a "compromise"
- **But merging is a long-term goal. The immediate goal is ensuring neither track's independence degrades.**

### Signs of violating Rule 3

- Write the zh-CN Skill first, then AI-translate it to English (or vice versa)
- Both tracks' Skill structures are identical, only language differs
- The "Chinese version" of a doc retains English grammatical structure
- Blurring language-specific design decisions under "the AI will understand anyway"

---

## Pre-Development Gate Checklist

**Any developer (human or Agent), before writing any implementation code or Skill definition, MUST complete this checklist in order, and include confirmation records in the PR or commit.**

### Phase A — Context Building

```
□ A1. The problem to solve is clearly stated in one sentence (in an Issue or design doc)
□ A2. Upstream/downstream data contracts are confirmed (cite specific Spine Contract and fields)
□ A3. Module boundaries are confirmed (cite MODULES.md module definition)
□ A4. Relevant PHILOSOPHY.md constraints are confirmed
□ A5. Design intent for both language tracks has been discussed separately
```

### Phase B — Essence Verification

```
□ B1. "Why is this module/Skill needed?" — answerable from first principles
□ B2. "What can you remove before it ceases to be itself?" — core capability boundary is clear
□ B3. At least two alternative approaches discussed, with documented rationale for choice and rejection
□ B4. No "just in case we need..." driven design decisions
□ B5. The simplest version of the solution is defined — no extra fields, steps, or abstractions
```

### Phase C — Adversarial Review

```
□ C1. Passes the 5-question review (see Rule 1)
□ C2. Independent viability of both language tracks confirmed
□ C3. Over-engineering detection passed (no signals triggered)
```

**Phase A + Phase B + Phase C all pass → Development may begin.**  
**Any fails → Return to discussion.**

---

## Continuous Improvement Checklist

These items should be checked after each development cycle:

| # | Check | Frequency |
|---|-------|-----------|
| 1 | Have the two language tracks' Skills drifted toward translation convergence? | After every Skill update |
| 2 | Were any design decisions made under "insufficient discussion"? If so, backfill discussion | End of each sprint |
| 3 | Have any module boundaries been blurred? Does MODULES.md need updating? | End of each sprint |
| 4 | Do the iron rules need revision? | Monthly |
| 5 | Are the 5 adversarial review questions still valid? | Monthly |

---

## Document Info

| Field | Value |
|-------|-------|
| Version | 1.0.0 |
| Created | 2026-07-27 |
| Scope | All Dianjing development activities |
| Enforceable | Yes — all developers (human and Agent) MUST comply |
| Amendment | Any rule change requires discussion + human maintainer approval |

---

> **Discipline does not constrain creativity — it protects creativity from being wasted on repeated rebuilds.**
>
> **Discuss to the essence. Design to the minimum. Keep both tracks independent.**
