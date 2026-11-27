# solved-conjectures
random lean proofs

## Layout

- `SolvedConjectures/<ConjectureName>/proof.lean`: the Lean proof, one directory per conjecture.
  The directory name must be a valid Lean module name (letters, digits, `_` — no hyphens), so the
  proof lives at module `SolvedConjectures.<ConjectureName>.proof`. Start the file with a bare
  `module` header line (required since Lean 4.36 when importing Mathlib, or CI fails on a
  warning).
- `SolvedConjectures/<ConjectureName>/README.md`: a human-readable description in the format below.
- `SolvedConjectures.lean`: the library root. Import every proof module here
  (`import SolvedConjectures.<ConjectureName>.proof`), or CI won't check it.
- Lean and Mathlib versions are pinned in `lean-toolchain` and `lakefile.toml` (Mathlib `v4.36.0`).

### Per-conjecture `README.md` format

```md
# <title>

<legible explanation of the conjecture>

## Proof
<explanation of the proof — or `[yet to be proven]` if none exists yet>

## Links
* [<link>](<link.url>)
```

`## Links` is optional; omit it when there are no references.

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
