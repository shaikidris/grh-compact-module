# `grh-compact-module` — Lean 4 `v4.35.0` Module-System Compatibility Port

A mechanical Lean `v4.35.0` `module`-system compatibility port of the compact edition (`grh-compact/`) of [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean) at pinned upstream commit `72fead102f663d5c7a407964a13dc0cf9d977207` (Apache-2.0; original proof by Levent Alpöge with Claude, Copyright 2026 Anthropic, PBC).

The original upstream README is preserved verbatim in [`UPSTREAM_README.md`](UPSTREAM_README.md), together with the unmodified upstream [`LICENSE`](LICENSE), [`NOTICE`](NOTICE), [`ATTRIBUTION.md`](ATTRIBUTION.md), and [`REFERENCES.md`](REFERENCES.md).

## Purpose of this port

This repository exists solely to allow downstream Lean `v4.35.0` packages built under the Lean `module` system (including Palomar Registry submissions) to `public import Main` without modifying the theorem statements or proofs beyond module-system compatibility.

- **Unchanged theorem interface:** `src/Statements.lean` and the five theorem statements in `src/Main.lean` (`riemannHypothesis`, `riemannZeta_eq_zero_re`, `LFunction_ne_zero_of_half_lt_re`, `LFunction_eq_zero_re`, `LFunction_eq_zero_re_of_isPrimitive`) are preserved verbatim from upstream `grh-compact@72fead102f663d5c7a407964a13dc0cf9d977207`, apart from the `module` / `public import` / `@[expose] public section` headers.
- **Full change audit:** See [`PORT_NOTES.md`](PORT_NOTES.md) and [`port-manifest.json`](port-manifest.json) for per-file SHA-256 hashes and the exact list of `92` manual adjustments across `794` ported modules (`83` Lean `v4.35.0` module-visibility fixes and `9` internal files renaming `nabla` to `borelNabla` to avoid a name collision with `PrimeNumberTheoremAnd.Wiener.nabla`).
- **Verification:** Lean `v4.35.0` (`mathlib4@56a005855ea17e0b0958f73ec801ae140b0a1679`), `794 / 794` modules built cleanly (`EXIT=0`), `0` `sorry`, `0` Palomar `source_requirements` issues, and all five `Main` theorems depend strictly on `[propext, Classical.choice, Quot.sound]`.

## Build

Requires Lean `v4.35.0` (pinned in `lean-toolchain`) and `mathlib4@56a005855ea17e0b0958f73ec801ae140b0a1679` (pinned in `lake-manifest.json`):

```bash
lake exe cache get
lake build Main
```

## License and Attribution

Licensed under the Apache License, Version 2.0. All upstream copyright, license, and attribution notices remain in [`LICENSE`](LICENSE), [`NOTICE`](NOTICE), [`ATTRIBUTION.md`](ATTRIBUTION.md), [`REFERENCES.md`](REFERENCES.md), and [`UPSTREAM_README.md`](UPSTREAM_README.md).
