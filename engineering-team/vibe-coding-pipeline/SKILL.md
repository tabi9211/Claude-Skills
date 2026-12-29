---
name: vibe-coding-pipeline
description: >
  A systematic, spec-gated pipeline for turning a plain-language app idea into
  shipped software, instead of unstructured vibe coding. Orchestrates a fixed
  Plan -> Design -> Build -> Test -> Deploy -> Maintain lifecycle with a hard
  gate at each handoff, built on the Velocity Skills, Fast Anything and
  Replica Skill tools. Use when a user says "let's build X", "I want to vibe
  code an app", "build this end to end", or wants a repeatable team/process
  for turning ideas into real applications rather than one-off generation.
version: 1.0.0
author: borghei
category: engineering-team
tags: [vibe-coding, spec-driven-development, pipeline, agents, velocity]
---

# Vibe Coding Pipeline

Vibe coding — describing what you want and letting an agent generate the code — is fast for prototypes and dangerous for anything that has to actually work, because the agent can confidently build the wrong thing, beautifully, with the real intent never written down anywhere. This skill is the fix: a fixed lifecycle with a written spec as the source of truth, and a hard gate between stages so nothing moves forward on vibes alone.

This does not require installing anything new. It orchestrates tools already set up in this environment: **Velocity Skills** (`velocity-grill`, `velocity-plan`, `velocity-ui`, `velocity-motion`, `velocity-code`, `velocity-review`, `velocity-unslop`, `velocity-taste`), **Fast Anything** (performance verification), and **Replica Skill** (`replica-deploy` and, for the clone-an-existing-app case, its full pipeline).

---

## The rule

**Never start Build without an approved spec. Never start Deploy without Test passing on real, run checks — not the model grading its own work.** Everything else below is detail; this is the part that actually makes it "systematic" instead of vibes with extra steps.

---

## The six stages

| Stage | Tool(s) | Produces | Exit criteria — what must be true before moving on |
|---|---|---|---|
| **1. Plan** | `velocity-grill` to interview out the ambiguity, then `velocity-plan` to turn it into a buildable plan | `SPEC.md`: problem, user stories, data model sketch, screen list, out-of-scope, ordered task list | The user has read `SPEC.md` and explicitly said it's right. Not "looks good" in passing — an actual approval. |
| **2. Design** | `velocity-ui` for the interface, `velocity-motion` for interaction/animation | `DESIGN.md` or token file: colour roles, type scale, component states, key screen layouts | Key screens are reviewed against the user's actual taste (`velocity-taste`), not generic defaults |
| **3. Build** | `velocity-code`, working one task from `SPEC.md` at a time, thin vertical slice first | Working code, one task at a time, each committed/checkpointed separately | Each task's code actually runs and does what that task said — not "looks plausible" |
| **4. Test** | `velocity-review` (behaviour/interface/wording/code review), `velocity-unslop` (generic-AI-look scan), real test execution for the project's stack, `fast-anything` if a perf-sensitive path was touched | A test/review report with concrete pass/fail per check | Every check in the report actually passed by being run, not estimated. Unresolved findings go back to Build, not forward to Deploy |
| **5. Deploy** | `replica-deploy`'s preflight gate (or the project's own deploy steps if it fits better): tests green, env vars, hosting, DNS, monitoring | A live, reachable deployment | The preflight gate passed and the user confirmed the live result, since deploys are a hard-to-reverse action |
| **6. Maintain** | Loop back to Plan for the next increment; `velocity-taste` persists preferences across increments so stage 2 doesn't restart from zero each time | A new `SPEC.md` increment | Same as stage 1 — approved before the next Build starts |

---

## Cloning vs. building original

If the actual task is "rebuild/clone an existing app" rather than build something original, use **Replica Skill's own pipeline** (`replica-recon` -> `replica-architect` -> `replica-design` -> `replica-build`/`replica-backend` -> `replica-test` -> `replica-diff` -> `replica-entrepreneur` -> `replica-brand` -> `replica-launch` -> `replica-deploy`) instead of stages 1-2 above — it already covers recon against the target, feature-parity diffing, and rebranding, which the velocity-based plan/design stages don't. Stages 3-6 (build, test, deploy, maintain) still apply the same way.

## Artifact contract

Keep these files in the project root, updated in place as the pipeline runs — they are the audit trail of which stage decided what, and what the next session (or next Claude Code conversation) needs to pick up where this one left off:

- `SPEC.md` — current approved spec (stage 1)
- `DESIGN.md` — design tokens/decisions (stage 2)
- `TASKS.md` — task list with status, checked off as Build completes each one
- A test/review report (whatever format `velocity-review` and the project's own test runner produce) from the most recent Test pass

A fresh conversation or a new session should be able to read these four and know exactly where the project stands, without re-deriving it from scratch.

## Common pitfalls

- **Skipping the Plan approval because the idea "seems obvious."** This is exactly the failure mode the research is warning about — simple-sounding requests hide cases nobody named, and that's what `velocity-grill`'s interview exists to surface.
- **Letting Test and Deploy blur together.** A check that hasn't actually been run (just reasoned about) does not count as passed — this is the single most common way "systematic" pipelines quietly become vibes again.
- **Re-running Design from scratch each increment.** `velocity-taste` exists precisely so stage 6 doesn't repeat stage 2's decisions — use it.
