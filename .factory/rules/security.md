# pvz-tetris-3d — Security & Risk Policy

## High-Risk Paths (Human Review Required)

Changes touching any of the following globs are automatically classified as **HIGH RISK** by `m-spec-and-loop review` and cannot auto-merge without human sign-off:

- `**/auth/**`
- `**/security/**`
- `**/billing/**`
- `**/payments/**`
- `**/migrations/**`
- `.github/workflows/**`
- `Dockerfile*`
- `.factory/guardrails.json`

## Non-Negotiable Checks

- Never commit credentials, private keys, tokens, or `.env` secrets.
- Validate all external inputs at system boundaries; avoid shell interpolation with untrusted arguments.
- Never swallow security, auth, or permission errors silently.
- Keep verification sandboxes isolated from production credentials and user data.
