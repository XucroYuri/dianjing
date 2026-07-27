# Spine — Studio Coordination Protocol

> **Spine is not a module. It's the shared language all modules speak.**

Every Dianjing module is independently developed and can run standalone. The Spine defines:

1. **Data Contracts** (`contracts/`) — JSON Schema definitions for every artifact that crosses module boundaries
2. **Examples** (`examples/`) — Concrete payloads showing what valid contracts look like
3. **Documentation** (`docs/`) — Human-readable contract specifications (bilingual)

## Core principles

| Principle | Meaning |
|-----------|---------|
| **Contract-first** | Modules don't call each other's code. They exchange Contract-compliant JSON artifacts through the Spine. |
| **Language-agnostic** | Schemas use English field names for tooling compatibility. Documentation is bilingual. Human-facing labels are localizable. |
| **Versioned** | Every contract artifact carries a `contract_version` field. Breaking changes increment the major version. |
| **Replaceable** | Any module implementation that produces/consumes these contracts is valid. Human, Agent, or third-party. |
| **AIGC-native** | Contracts are designed for AI batch generation + human curation workflows (variants, selection markers, refinement flags). |

## Contract inventory

| Contract | File | Producer(s) | Consumer(s) |
|----------|------|-------------|-------------|
| **Project** | `project.schema.json` | Human / Spine | All modules |
| **Script** | `script.schema.json` | Module 1 (Scriptwriting) | M2 (Art), M3 (Animation), M4 (Voice) |
| **Art** | `art.schema.json` | Module 2 (Art Direction) | M3 (Animation), M5 (Editing) |
| **Animation** | `animation.schema.json` | Module 3 (Animation) | M5 (Editing) |
| **Audio** | `audio.schema.json` | Module 4 (Voice) | M5 (Editing) — *defined later* |
| **Output** | `output.schema.json` | Module 5 (Editing) | M6 (Operations) — *defined later* |
| **Notes** | `notes.schema.json` | Any module | Any module |

## Flow

```
Human/Spine
    │
    ├─ Project Contract ──────────────────────────────► (all modules)
    │
    ▼
Module 1 (编剧)
    │
    ├─ Script Contract ──────► Module 2 (美术)
    │                              │
    │                     Art Contract ──────► Module 3 (动画)
    │                                              │
    │                                Animation Contract ──► Module 5 (剪辑)
    │                                                           │
    │                                              Output Contract ──► Module 6 (运营)
    │
    └─ Script Contract ──────► Module 4 (配音)
                                   │
                              Audio Contract ──► Module 5 (剪辑)

    Notes ──► (any module ←→ any module, via Notes Contract)
```

## Version policy

```
MAJOR.MINOR.PATCH

MAJOR — Breaking change: old consumers can't read the new schema
MINOR — New optional fields added; old consumers still work
PATCH — Documentation fix, example update, field description clarification
```

Current versions (2026-07-27):

| Contract | Version |
|----------|---------|
| Project | 0.1.0 |
| Script | 0.1.0 |
| Art | 0.1.0 |
| Animation | 0.1.0 |
| Notes | 0.1.0 |
