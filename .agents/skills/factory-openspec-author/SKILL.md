---
name: factory-openspec-author
description: "Author Ralph-safe OpenSpec artifacts (proposal.md, design.md, specs/*/spec.md, tasks.md) grounded in the project's Feature Map and Architectural Rules so multi-spec-and-loop can execute autonomously without mid-loop handoffs."
---

# Factory OpenSpec Authoring (`factory-openspec-author`)

Before authoring or editing an OpenSpec change under `openspec/changes/<change>/`, read:
1. `.factory/feature-map/README.md` and affected feature files
2. `.factory/rules/architecture.md` and `.factory/guardrails.json`
3. `docs/OPENSPEC-RALPH-BP.md` (or the installed factory best-practice rules)

## Rules

1. **Resolve all policy in `design.md`:** Zero "maybe X or Y" ambiguity once the loop starts.
2. **Feature-Map alignment:** Name which Feature Map entries are created or modified and update their verification expectations in the final task.
3. **Self-contained, self-validating `tasks.md` checkboxes:** Every `- [ ]` checkbox MUST include:
   - One clear outcome (split if you need "and" twice)
   - `Scope:` exact files/directories
   - `Change:` observable post-condition
   - `Done when:` concrete runnable command(s) + expected result that prove this task works before moving to the next task (prefer narrowest verifier first; reserve broad gates for pre-flight baseline and final integration/cleanup)
   - `Stop and hand off if:` ONLY genuine unresolvable blockers (contradictory requirements risking major rework, irreversible/destructive changes, missing external secrets) — never trigger-happy wording for minor ambiguities
4. **Away-From-Keyboard (AFK) autonomy bias:**
   - Assume the operator is away from the keyboard until the entire run finishes.
   - Do NOT design tasks that interrupt the loop for minor judgment calls, naming preferences, or non-blocking follow-ups. Instruct implementers to follow existing repo conventions, log assumptions/deferred polish in `.ralph/NOTES.md`, and handle non-blocking cleanups in the final integration/cleanup task when no major rework is involved.
   - **Reserve manual-only work strictly for the end:** Zero `[manual]` checkboxes mid-loop. Automate browser/UI verification via Chrome DevTools MCP whenever possible; put truly human-only checks at the bottom under `## Manual verification (operator-only, post-loop)` using `- [op]` bullets.
5. **Run pre-scan & validate:** Run `openspec validate <change> --strict` and `m-spec-and-loop build --prescan --change <change>` before starting execution.
