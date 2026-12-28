# Bootstrap Manifest Smoke Test

**Owning Paths:**
- `tests/smoke.test.js`
- `vitest.config.js`
- `package.json`

## Sub-features

- Runs Vitest in the Node environment over `tests/**/*.test.js`
- Asserts the package name is `pvz-tetris-3d` and that `three` and `vite` are declared as dependencies

## How to get to it (user POV)

- Entry point: `npm test`
- Expected outcome: `npm test` exits 0 and reports one passing test file (`tests/smoke.test.js`) with one passing test confirming the package name, the `three` dependency, and the `vite` devDependency.

## Driving it with chrome-devtools-mcp

1. From the repository root run `npm test` (mapped to `vitest run`) and assert exit code 0.
2. Assert output includes `tests/smoke.test.js` and reports 1 passing test with no failed or skipped tests.
3. Save the full test stdout/stderr and exit code into evidenceDir.

## Gotchas

- `vitest.config.js` uses `environment: 'node'` and includes only `tests/**/*.test.js`; this suite does not execute browser or DOM code.
- The test checks manifest metadata only and does not import `src/main.js`, render the banner, or verify Three.js usage.
- `npm test` is a developer-facing gate, not proof of any README-described gameplay capability.
