# Factory Skill Evals (`m-spec-and-loop eval`)

Follow Lauren Tan's **Skill Eval** discipline: never trust a verification skill until you prove it:
1. Returns **PASS** on the healthy baseline app.
2. Returns **FAIL** when a real bug (`mutant.patch`) is injected into the app.

## Creating an Eval Fixture

```bash
m-spec-and-loop eval init login-broken-submit
```

This scaffolds `.factory/evals/login-broken-submit/` with:
- `eval.json` — target feature(s), expected failure reason, optional URL/command overrides
- `mutant.patch` — a unified `git diff` patch introducing one realistic bug

Run all evals with:

```bash
m-spec-and-loop eval
```
