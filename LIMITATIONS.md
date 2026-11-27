# Limitations

Honest limits of Professional Calculator (`3.25.0`). Overclaiming costs more credibility than any limitation. (Build Standard B41.)

## Not tested / scope limits

- **IEEE-754 double precision:** Floating-point routines use standard 64-bit IEEE-754 doubles (53-bit significand). Arbitrary-precision floats are not implemented; exact BigInt arithmetic is restricted to rational numbers (`math/rational.js`) and combinatorics (`math/combinatorics.js`).
- **Single-threaded dense linear algebra:** Matrix routines are dense and single-threaded in JavaScript. Intended for interactive dimensions up to a few hundred; not a sparse, distributed, or GPU replacement for BLAS/LAPACK/NumPy.
- **CAS is intentionally "lite":** `math/symbolic.js` supports pattern-based differentiation and elementary integration; it does not perform general symbolic equation solving, integration by parts, partial fractions, or non-elementary antiderivatives (it throws rather than guessing).
- **Canvas visual rendering:** Interactive 2D/3D graphing (`grapher.js`) and physics/quantum simulations (`simlab.js`) test mathematical kernels in Jest (`tests/graphlab.test.js`) and DOM accessibility in `jsdom`, not pixel-level headless browser rendering across Chromium/Firefox/WebKit.
- **Machine-dependent benchmarks:** Throughput figures in `README.md` are representative single-machine snapshots (`npm run bench` on one host) and vary substantially across CPUs, OSes, and Node versions (for example, local Windows Node v25.8.2 measured 68.47M ops/s for `gamma` vs. README's ~124M ops/s).

## Platforms

| OS | Status |
|---|---|
| Linux | Tested in GitHub Actions CI (`ubuntu-latest`, Node 20, 22, and 24) |
| Windows | Tested locally on Windows x64 (Node v25.8.2: `lint`, `typecheck`, `test` 42/42 suites / 1123/1123 tests, `bench` all pass) |
| macOS | Untested in CI; pure ES modules + Node/browser runtime has no OS-specific dependencies |

## Sample sizes and statistics

No empirical user studies or experimental statistical claims. Statistical distribution routines (`math/stats.js`, `tests/math/hypothesis.test.js`) are verified against known closed-form values and standard textbook tables.

## Literal versus metaphor

| Term used | Literal meaning in current codebase | Metaphor or boundary? |
|---|---|---|
| "Tier-1" (in README Scope section) | Author's quality target for interactive, single-machine, zero-dep double-precision browser math | Informal editorial phrasing, not a formal external certification or benchmark tier |
| "Quantum 3D/4D Visualizer" (`simlab.js`) | Hydrogen orbital probability clouds, 4D tesseract projection onto 2D canvas, 1D Gaussian wave-packet dispersion | Educational classical visualization/simulation, not a quantum hardware interface or many-body solver |
| "Physics Engine" (`simlab.js`) | Three fixed educational simulations (RK4 double pendulum, velocity-Verlet N-body gravity, projectile + quadratic drag) | Fixed classroom models, not a general rigid-body/collision physics engine |
| "48-calculator suite (257 operations)" | Data-driven tabbed UI (`suite.js`) invoking functions from the 28 modules in `math/` | UI catalog over the shared engine, not 48 independent numerical backends |

## Known issues and owner-only items

- `LICENSE` currently references a legacy LLC name in its copyright line; modifying `LICENSE` is reserved for the repository owner.
- `README.md` throughput table lists representative numbers from a different machine/CPU than the 2026-11-27 Windows verification run (both are real runs, machine-dependent).

## Corrections to past claims

- **2026-11-27:** Replaced the legacy LLC name in `README.md` License section with Alexander Stephen Donahue (Independent Researcher, Spokane, WA, USA; ORCID `0009-0006-8168-9648`). Removed R4-banned `.coderabbit.yaml`, `.github/dependabot.yml`, and `.github/pull_request_template.md`, and updated `SECURITY.md` to remove the stale Dependabot reference.
