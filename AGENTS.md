# pvz-tetris-3d — Agent Operating Manual

> Follow the **Inverse Trust Pyramid**: enforce rules in architecture, types, and deterministic guardrails first; prove behavior live with runtime verification; keep prose minimal.

## Factory Sources of Truth

- **Factory Mode:** `external` — Target repository: `../pvz-tetris-3d` (never add `.factory/` or `openspec/` files into the target repo)
- **Feature Map:** `.factory/feature-map/README.md` (routes, owning paths, live Chrome DevTools MCP verification recipes)
- **Architectural Rules:** `.factory/rules/architecture.md` & `.factory/rules/security.md`
- **Deterministic Guardrails:** `.factory/guardrails.json` (run `m-spec-and-loop guardrails check`)
- **OpenSpec Workflow:** `openspec/` (task contract in `openspec/OPENSPEC-RALPH-BP.md`)
- **Installed Skills:** `.agents/skills/` (23 curated factory & pstack skills)

## Core Commands

- `npm test` — Vitest unit & integration test suite
- `npm run build` — Vite production bundle verification
- `m-spec-and-loop guardrails check` — Deterministic boundary, pattern, and build/test checks
- `m-spec-and-loop run --change <slug>` — Full 3-role pipeline (Builder -> Chrome DevTools Verifier -> Isolated Reviewer)
- `m-spec-and-loop verify --change <slug>` — Standalone Chrome DevTools MCP runtime verification
- `m-spec-and-loop review --change <slug>` — Standalone deterministic guardrails + isolated diff review
- `m-spec-and-loop eval` — Mutation-based verifier skill evaluation

## Rule Enforcement Table

| Rule | Enforced By |
| :--- | :--- |
| Never commit secrets, debugger, or `alert()` calls | `.factory/guardrails.json` (`m-spec-and-loop guardrails check`) |
| `src/engine/**` stays pure (no `three`, `src/scene`, `src/ui`) | `.factory/guardrails.json` (`no-engine-to-*`) |
| `src/ui/**` stays decoupled from `three` | `.factory/guardrails.json` (`no-ui-to-three`) |
| Keep `AGENTS.md` concise (< 80 lines) | `m-spec-and-loop maintain` & `guardrails check` |
| Prove 3D UI & gameplay live with saved screenshots | `m-spec-and-loop verify` (`factory-verify` + Chrome DevTools MCP) |
| Never review your own code in Builder context | `m-spec-and-loop review` (isolated session, confidence >= 80) |
| Keep OpenSpec tasks loop-safe (zero `[manual]` mid-loop) | `m-spec-and-loop build --prescan` & `OPENSPEC-RALPH-BP.md` |

## Escalation Rule

When a review critique happens twice, promote it into `.factory/guardrails.json` (`m-spec-and-loop guardrails add`) instead of adding more prose here.
