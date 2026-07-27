# AGENTS.md — Notes for humans and coding agents

This repository is the home of **Dianjing (点睛)**, an AI agent–driven full-pipeline animation studio project.

If you are an autonomous coding agent (or a human driving one), read this before making changes.

---

## Project one-liner

**Dot the eye, don’t only draw the dragon.**  
Full-pipeline animation production via specialized agents, with production-literate quality loops.

---

## Current state

| Item | State |
|------|--------|
| Product code | **Not started** (scaffold/docs only) |
| Stack | **TBD** — do not invent a full monorepo stack unprompted |
| Brand | Locked: **Dianjing / 点睛** |
| License | **Proprietary** — All Rights Reserved |

Prefer **design discussion and small doc PRs** over premature frameworks.

---

## Development discipline ⚠️ MANDATORY BEFORE CODE

Read and complete the [Pre-Development Gate Checklist](./docs/DEV-DISCIPLINE.en.md#pre-development-gate-checklist) in `docs/DEV-DISCIPLINE.en.md`.

Three iron rules: **Discussion First** · **First Principles** · **Bilingual Parallelism**.  
You MUST pass adversarial review before writing any implementation.

---

## Hard rules

1. **Do not rename** the project, slogan, or core metaphor without explicit human maintainer approval.  
2. **Do not add dependencies** or scaffold apps/services unless the user explicitly asked to implement.  
3. **Do not commit secrets**, `.env` files, private keys, or unlicensed media.  
4. **Do not scrape or vendor** commercial animation IP “for demos.”  
5. **Do not attribute** this project to other studios or individuals.  
6. **Match existing doc tone**: bilingual when touching README-level text; precise craft language.  
7. **Retake culture**: if a change is wrong, fix forward with a clear commit — don’t silent-rewrite shared history unless asked.

---

## Where truth lives

| Topic | English | 中文 |
|-------|---------|------|
| Public pitch | `README.md` (bilingual) | `README.md` |
| Goals | `docs/VISION.en.md` | `docs/VISION.zh-CN.md` |
| Constraints / taste | `docs/PHILOSOPHY.en.md` | `docs/PHILOSOPHY.zh-CN.md` |
| Sequencing | `docs/ROADMAP.en.md` | `docs/ROADMAP.zh-CN.md` |
| Architecture | `docs/ARCHITECTURE.en.md` | `docs/ARCHITECTURE.zh-CN.md` |
| Language policy | `docs/LANG_POLICY.md` (bilingual) | `docs/LANG_POLICY.md` |
| Human norms | `CONTRIBUTING.md` / `docs/CONTRIBUTING.zh-CN.md` | Same |
| Behavior | `CODE_OF_CONDUCT.md` / `docs/CODE_OF_CONDUCT.zh-CN.md` | Same |
| Agent collaborator guide | `AGENTS.md` / `docs/AGENTS.zh-CN.md` | Same |
| Development discipline | `docs/DEV-DISCIPLINE.en.md` / `docs/DEV-DISCIPLINE.zh-CN.md` | Pre-dev gate |

If code and docs disagree later, **fix the lie** — don’t leave dual sources of truth.

---

## Suggested agent behavior on this repo

### When the user is designing (discussion mode)

- Ask clarifying questions; propose options with tradeoffs.  
- Do **not** jump to implementing services, UIs, or model clients.  
- Capture decisions as doc PRs when asked.

### When the user explicitly asks to implement

- Re-read VISION + PHILOSOPHY.  
- Prefer a thin vertical slice over a wide empty architecture.  
- Keep artifacts versionable (shot IDs, note objects, model/prompt metadata).  
- Add tests around pure logic; don’t pretend flaky gen tests are green virtue.  
- Update ROADMAP checkboxes only when exit criteria are truly met.

### Quality bar aligned with the name

Before calling work “done,” ask:

> Does this help **dot the eye** (life, timing, reviewability, continuity), or only **draw a larger dragon** (more files, more models, more surface)?

---

## Glossary seeds (non-exhaustive)

| Term | Meaning here |
|------|----------------|
| 点睛 Dianjing | Project name; grant aliveness |
| 意在笔先 | Intent/spec before mass generation |
| 形神 | Form + spirit (consistency + performance) |
| 气韵 | Higher-order “living breath” / appeal |
| 一拍二 | Default production stepping mindset |
| 动检 | Motion/inbetween QC |
| 修型 | Model-fix / identity repair |
| 重康 / retake | Directed redo loop |
| 律表 / 摄影表 | Timing / exposure sheets as data |
| Settei | Continuity design package |
| BANK | Reused cut; powerful, easy to abuse |

---

## Security quick check

- No real API keys in examples — use placeholders.  
- No production customer data in fixtures.  
- Media fixtures must be clearly licensed or original.

---

## Motto (do not dilute)

```text
We don’t just draw the dragon. We dot the eye.
不只画龙，更要点睛。
```
