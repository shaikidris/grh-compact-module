# Lean 4 `v4.35.0` Module-System Port Notes (`grh-compact-module`)

This repository is a Lean `v4.35.0` `module`-system port of the compact edition (`grh-compact/`) of [`lsernau/grh-lean`](https://github.com/lsernau/grh-lean) at pinned upstream commit `72fead102f663d5c7a407964a13dc0cf9d977207` (Apache-2.0; original proof by Levent Alpöge with Claude).

All upstream attribution, license, and reference files (`LICENSE`, `NOTICE`, `ATTRIBUTION.md`, `REFERENCES.md`, and the verbatim upstream README preserved as `UPSTREAM_README.md`) are kept intact.

## Why this port exists

Palomar Registry (`PalomarSubmission@e54accd4`) requires every Lean source file in a submitted package and its dependencies to use the Lean `v4.35.0` `module` system (`module` header and `public import` / `@[expose] public section`), because Lean `v4.35.0` rejects `public import Main` when the imported `Main.lean` lacks a `module` header.

## Summary of changes from upstream `grh-compact@72fead10`

- **Exact upstream theorems preserved verbatim:** `src/Statements.lean` and `src/Main.lean` are unchanged from upstream `grh-compact@72fead102f663d5c7a407964a13dc0cf9d977207` except for the three-line `module` / `public import` / `@[expose] public section` header.
- **Full 794-module port:** All `794` Lean files under `src/` were mechanically ported to Lean `v4.35.0` `module` mode (`port-manifest.json` records `input_sha256`, `mechanical_sha256`, and `output_sha256` for every file).
- **Manual module-compatibility adjustments (`83` files):** Minimal syntactic adjustments for Lean `v4.35.0` `module` mode (e.g., inlining `variable (... := by ...)` `autoParam` lemmas, replacing tactic-mode definitions that leaked `_private..._simp_1` constants across module boundaries with equivalent term-mode definitions, and supplying explicit instances where `backward.isDefEq.respectTransparency` tightened definitional reduction).
- **Single cross-package name collision fix (`9` files):** Renamed the internal root-level definition `nabla` (`Lib.General.Algebra.ZerosCostDegree`) to `borelNabla` across `9` internal files (`20` occurrences) to eliminate the unique environment constant collision with `PrimeNumberTheoremAnd.Wiener.nabla` when linking both `GRH` and `PrimeNumberTheoremAnd` in downstream formalizations (`port-manifest.json` total `manual_edit_count = 92`).

## Verification

- Toolchain: `leanprover/lean4:v4.35.0`, `mathlib4@56a005855ea17e0b0958f73ec801ae140b0a1679`.
- Full build of target `Main` (`794 / 794` `.olean` modules): `EXIT=0` (`9,841` Lake jobs).
- `#print axioms` on all five `Main` theorems (`riemannHypothesis`, `riemannZeta_eq_zero_re`, `LFunction_ne_zero_of_half_lt_re`, `LFunction_eq_zero_re`, `LFunction_eq_zero_re_of_isPrimitive`): strictly `[propext, Classical.choice, Quot.sound]`.
- Lexical audit across all `794` files: `0` occurrences of `sorry`, `admit`, `sorryAx`, `native_decide`, `ofReduceBool`, or custom `axiom`.
- Palomar `source_requirements.inspect_lean_sources`: `794` files checked, `0` issues (`module_required: true`, `maximum_lines: 10000`).
