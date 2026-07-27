# Roadmap · 路线图

Living document. Dates are intentional placeholders until the first architecture discussion locks stack and scope.

---

## L0 — Identity & scaffold *(current)*

- [x] Name: **Dianjing / 点睛**
- [x] Public repo + MIT license
- [x] Vision, philosophy, contributing, conduct, agent notes
- [ ] Architecture discussion (stack, monorepo shape, artifact model)
- [ ] Glossary (CN/EN craft terms used in product)

---

## L1 — Studio data spine

- [ ] Project / sequence / scene / shot / cut graph
- [ ] Versioned artifacts (board, layout, keys, color, comp)
- [ ] Note & retake objects (who, on what, resolution)
- [ ] Continuity contracts (character, prop, palette, world)

**Exit criteria:** A vertical slice can be *described* end-to-end as data, without agents yet.

---

## L2 — First crew (human-in-the-loop)

- [ ] Role interfaces: planner, board, layout, key, critic
- [ ] Gate: human approve / request retake
- [ ] Minimal UI or CLI to run a cut through the graph
- [ ] Logging: prompts, seeds, model IDs, costs — reproducible enough to debug

**Exit criteria:** One short cut from brief → reviewable frames with notes stored.

---

## L3 — Closed quality loop

- [ ] 动检-style automated checks (gross errors)
- [ ] 修型-style consistency assist
- [ ] Retake cycle UX that production people recognize
- [ ] On-twos / on-ones (or equivalent) as explicit modes

**Exit criteria:** A multi-cut micro-short survives 2–3 retake rounds without losing continuity.

---

## L4 — Production defaults & style contracts

- [ ] Settei / model-sheet enforcement tools
- [ ] Color script → shot palette binding
- [ ] Budget flags (hero cut vs bankable cut)
- [ ] Pluggable render/comp backends

**Exit criteria:** Two distinct visual styles on the same narrative spine.

---

## L5 — Studio readiness

- [ ] Multi-user roles and permissions
- [ ] Dailies / review session workflow
- [ ] Export packages for editorial
- [ ] Deployment story (local-first and/or hosted)

**Exit criteria:** An external small team can run a week-long pilot without core authors in the room.

---

## Explicitly later / maybe never

- Full editorial NLE replacement  
- Realtime game engine character AI as primary path  
- Claiming “replace the director”  

---

## How we change this doc

- Roadmap shifts land in PRs with a one-paragraph “why.”  
- Completed items move to checkboxes; canceled items are struck with reason, not silently deleted.
