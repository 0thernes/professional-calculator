# AGENTS.md

Canonical instructions for every coding agent working in this repository (Codex, OpenCode, Claude Code, Gemini CLI, Antigravity, Cursor, Grok Build, Grok Bot, and others).
`CLAUDE.md`, `GEMINI.md`, `.cursor/rules/build-standard.mdc`, and `llms.txt` only point here. Edit this file, never the pointers.
This repository targets Build Standard for LLMs v1.2.0.

## Project

- Name: Professional Calculator (`professional-calculator`)
- Purpose: Zero-dependency, framework-free scientific computing engine (28 math modules) and interactive browser workstation (48-calculator suite, 2D/3D grapher, physics/quantum sim lab, knowledge atlas).
- Maintainer: Alexander Stephen Donahue (Independent Researcher, Spokane, WA, USA; ORCID `0009-0006-8168-9648`; `0_0@0thernes.art`)
- Manifest: [repo.yaml](repo.yaml)
- Version: [VERSION](VERSION) (`3.25.0`, matching [package.json](package.json), [CHANGELOG.md](CHANGELOG.md), and [CITATION.cff](CITATION.cff))
- Stack: Vanilla ES2022 JavaScript with strict JSDoc TypeScript checking (`tsc --noEmit`, `checkJs: true`), zero runtime dependencies, no bundler/build step; dev tooling: Jest (`--experimental-vm-modules`), ESLint flat config, TypeScript 5.4+.
- Layout:
  - `math/`: 28 pure-JS scientific computing modules (`parser.js`, `complex.js`, `rational.js`, `matrix.js`, `decomposition.js`, `calculus.js`, `stats.js`, `finance.js`, `signal.js`, `symbolic.js`, `quantum.js`, `physics.js`, etc.) + `index.js` facade
  - `index.html`, `styles.css`, `main.js`, `controller.js`, `view.js`, `state.js`, `history.js`, `repl.js`, `suite.js`, `grapher.js`, `simlab.js`, `stem.js`, `knowledge.js`: Zero-build browser workstation
  - `knowledge/`: 617-entry mathematics study atlas data
  - `tests/`: 42 Jest test suites (`tests/*.test.js`, `tests/math/*.test.js`) with 1,123 closed-form-anchored tests
  - `bench/`: Throughput and `O(n^3)` scaling benchmark harness (`bench/bench.js`)
  - `docs/`: Architecture, data model, complexity analysis, 500-point audit, math study atlas
- Status: Active

## Commands

Every command must work from a clean clone (Node.js >= 18):

- Install dev deps: `npm ci --no-audit --no-fund`
- Serve locally: `npm run serve`
- Lint: `npm run lint`
- Strict type check: `npm run typecheck`
- Tests: `npm test` (or `npm run test:coverage`)
- Benchmarks: `npm run bench`

## Hard rules

- R1. Nothing may gate, block, or slow a commit or push. No branch protection, no required status checks, no commit or tag signing requirements, no git hooks (`pre-commit`, `pre-push`, `commit-msg`), no push protection, no merge queues, and no coverage, lint, SAST, or SBOM requirement that fails or blocks anything; those tools may only report.
- R2. Commit and push straight to `main`. No pull requests and no feature branches. Fixes for failing checks are follow-up commits to `main`.
- R3. CI is informational. CI reports results on every push. A red CI run is a finding to fix, never a barrier.
- R4. Banned tools and files. No Dependabot or Renovate auto-PRs, no PR templates, no CodeRabbit, no Copilot review or `.github/copilot-instructions.md`, no `FUNDING` file unless the owner asks.
- R5. One-person lean, not corporate. Prefer one file over a framework, one command over a checklist, plain text over portals.
- R6. Never fabricate. Every claim, number, badge, screenshot, and test result must come from a real run of the current code. Unverified means labeled unverified.
- R7. Classify every finding as exactly one of: `bug`, `error`, `issue`, `problem`, `concern`, `dilemma`, `conflict`, `gap`, `hole`, `blindspot`.
- R8. Precedence when rules collide: owner's explicit instruction, then these hard rules, then Build Standard v1.2.0 items, then ecosystem conventions.

## Key project docs

- [README.md](README.md): feature matrix, quick start, numerical methods, architecture, scope
- [CLAIMS.md](CLAIMS.md): verifiable claims mapped to commands, tests, and falsification criteria
- [LIMITATIONS.md](LIMITATIONS.md): precision, scale, CAS-lite boundaries, and literal-versus-metaphor table
- [REPLICATION.md](REPLICATION.md): step-by-step clean-clone verification protocol
- [SECURITY.md](SECURITY.md): client-side threat model and vulnerability reporting
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): layering and module dependency graph
- [docs/COMPLEXITY.md](docs/COMPLEXITY.md): time/space complexity reference

## Known traps

- Keep runtime dependencies strictly at zero: never add packages to `dependencies` in `package.json`, and keep all browser module paths relative so GitHub Pages works under `/professional-calculator/`.
- Never introduce `eval` or `new Function` in expression evaluation or graphing code; the Pratt parser (`math/parser.js`) is the security boundary.
- Do not modify `LICENSE` without explicit owner authorization; its copyright holder line is owner-controlled.
- On Windows paths containing brackets (`[...]`), always pass `-LiteralPath` in PowerShell; Jest config already uses bracket-safe test globs.
