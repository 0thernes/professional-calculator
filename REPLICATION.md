# Replication protocol

How anyone can reproduce the verified lint, strict type-check, test, coverage, and benchmark checks of Professional Calculator (`3.25.0`) on a clean clone. (Build Standard B43, B44.)

## Requirements

- Hardware: Any standard CPU, >= 512 MB RAM.
- OS: Linux, Windows, or macOS.
- Toolchain: Node.js >= 18 (tested in CI on Node 20, 22, 24; verified locally on Windows Node `v25.8.2`).

## Steps

```bash
git clone https://github.com/0thernes/professional-calculator.git
cd professional-calculator
npm ci --no-audit --no-fund
npm run lint
npm run typecheck
npm test
npm run test:coverage
npm run bench
```

To launch the zero-build browser application locally:

```bash
npm run serve
```

## Expected results

| Command | Expected outcome | Tolerance | Typical runtime |
|---|---|---|---|
| `npm run lint` | Exit 0, 0 ESLint errors | Exact | ~2 s |
| `npm run typecheck` | Exit 0, 0 TypeScript diagnostics | Exact | ~3 s |
| `npm test` | 42/42 suites passed, 1,123/1,123 tests passed | Exact | ~15 s |
| `npm run test:coverage` | Exit 0; >= 90% stmts/lines, >= 85% funcs, >= 80% branches | Thresholds enforced | ~18 s |
| `npm run bench` | Exit 0; prints throughput and `O(n^3)` matrix scaling table | Machine-dependent throughput | ~5 s |

## Reporting

Open an issue using `.github/ISSUE_TEMPLATE/numerical_bug.md` (or `feature_request.md`) with your OS, Node version, and exact command output, classified as `bug`, `error`, or `problem`.

## Replication log

| Date | Who (person or independent agent) | Machine and OS | Version | Outcome | Link |
|---|---|---|---|---|---|
| 2026-11-27 | Automated hardening audit agent | Windows x64, Node v25.8.2 | 3.25.0 | Pass: `lint` 0 errors, `typecheck` 0 errors, `test` 42/42 suites (1123/1123 tests), `test:coverage` pass, `bench` exit 0 | `package.json`, `.github/workflows/ci.yml` |
