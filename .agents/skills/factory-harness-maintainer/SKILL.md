---
name: factory-harness-maintainer
description: "Maintains the software factory harness: keeps AGENTS.md lean (<80 lines), reconciles Feature Map drift, promotes repeated code-review lessons into deterministic .factory/guardrails.json rules, and runs scheduled hygiene routines."
---

# Factory Harness Maintainer (`factory-harness-maintainer`)

Follow the **Inverse Trust Pyramid**:
1. Codebase structure & ownership boundaries first
2. Types, static analysis, and deterministic `.factory/guardrails.json` rules second
3. Automated runtime verification (`factory-verify` + Feature Map + `m-spec-and-loop eval`) third
4. Prose instructions (`AGENTS.md` / skills) last — minimal and strictly under 80 lines

## Maintenance Checklist

1. **AGENTS.md audit:** Ensure `AGENTS.md` stays concise (< 80 lines), accurate, free of stale paths, and maintains a clear **Rule -> Enforcement Mechanism** table. Remove prose rules once a deterministic guardrail enforces them.
2. **Feature Map reconciliation:** Verify every file listed in `.factory/feature-map/README.md` exists, every owning path exists in the repo, and newly added routes/commands are mapped.
3. **Promote repeated mistakes:** Scan recent review reports in `.factory/evidence/` and git history. Any critique that occurred twice MUST be promoted into a deterministic check in `.factory/guardrails.json` (forbidden pattern, module boundary rule, or CI command) and proven against a real violation.
4. **Skill Eval freshness:** Verify `.factory/evals/` fixtures still run cleanly (baseline passes, mutant fails).
5. **Output summary:** Report concrete drift fixed, new guardrails proposed/added, and any product regressions left untouched for dedicated OpenSpec changes.
