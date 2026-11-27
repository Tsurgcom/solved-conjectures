# solved-conjectures
random lean proofs

## Layout

- `SolvedConjectures/<Name>.lean`: one file per result.
- `SolvedConjectures.lean`: the library root. Import every proof file here, or CI won't check it.
- Lean and Mathlib versions are pinned in `lean-toolchain` and `lakefile.toml` (Mathlib `v4.36.0`).

## Building locally

```sh
lake exe cache get   # download prebuilt Mathlib
lake build --wfail   # build; any warning (including `sorry`) is an error
```

## CI

`.github/workflows/lean.yml` runs on the self-hosted runner with labels `self-hosted` and `helium`,
on every push to a branch of this repository (and manually through "Run workflow"). A PR opened from
such a branch shows the result as a check. A build fails on:

- any compile error or warning, including `sorry`;
- `axiom` declarations, `native_decide`, `implemented_by` or `extern` in proof files.

PRs from forks are not run, because the repository is public and the runner is a self-hosted machine.
