# Claims ledger

Every number or promise in the README and docs maps to the command that produces it, the test that checks it, and the observation that would prove us wrong. No row, no claim. (Build Standard B04, B05, B42.)

| ID | Claim (exact or scoped) | Where it appears | Command | Test | Refuted if | Last verified value | Date | Status |
|---|---|---|---|---|---|---|---|---|
| C01 | 42 Jest test suites and 1,123 closed-form-anchored tests pass with 0 failures | `README.md` (badges, Testing) | `npm test` | `tests/**/*.test.js` (42 suites) | Any test suite or test fails, or total passing test count differs from 1,123 | `Test Suites: 42 passed, 42 total; Tests: 1123 passed, 1123 total` | 2026-11-27 | verified |
| C02 | V8 coverage meets or exceeds configured thresholds (90% stmts/lines, 85% funcs, 80% branches) | `README.md` (Testing), `.github/workflows/ci.yml` | `npm run test:coverage` | Jest V8 coverage thresholds in `package.json` | Coverage drops below thresholds or `npm run test:coverage` exits non-zero | 98.7% stmts / 88.61% branch / 96.62% funcs / 98.7% lines | 2026-11-27 | verified |
| C03 | Strict TypeScript JSDoc type-checking (`tsc --noEmit`, `checkJs: true`) passes with zero errors | `README.md` (Type safety) | `npm run typecheck` | `tsconfig.json` | `tsc --noEmit` exits non-zero or emits any diagnostic | Exit 0 (0 errors) | 2026-11-27 | verified |
| C04 | ESLint flat config passes with 0 errors across the codebase | `README.md` (badges, Development) | `npm run lint` | `eslint.config.js` | `eslint .` exits non-zero or reports errors | Exit 0 (0 errors) | 2026-11-27 | verified |
| C05 | Zero runtime dependencies (`package.json` contains only `devDependencies`, no `dependencies`) | `README.md` (Zero dependencies) | `node -e "const p=require('./package.json'); if (p.dependencies && Object.keys(p.dependencies).length) process.exit(1); console.log('0 runtime deps')"` | `package.json` | Any runtime package appears under `dependencies` or browser modules import bare npm specifiers | 0 runtime dependencies | 2026-11-27 | verified |
| C06 | Benchmark harness executes without errors and reports throughput + empirical `O(n^3)` matrix scaling | `README.md` (Performance), `.github/workflows/ci.yml` | `npm run bench` | `bench/bench.js` | `npm run bench` throws or exits non-zero | Exit 0 on Node v25.8.2 Windows x64 (machine-dependent; e.g. `gamma` 68.47M ops/s, `normalCdf` 22.24M ops/s, Black-Scholes 6.10M ops/s) | 2026-11-27 | verified |
| C07 | Expression engine uses no `eval` or `Function` constructor | `README.md` (The expression engine), `SECURITY.md` | `git grep -nE "\\beval\\(|new Function\\(" math/ controller.js repl.js grapher.js simlab.js` | `tests/math/parser.test.js` | Any executable `eval(` or `new Function(` call exists in shipped runtime modules | 0 executable occurrences | 2026-11-27 | verified |

Status is one of: `verified`, `unverified`, `retracted`. Retractions stay in the table with the reason.
