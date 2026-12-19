# Changelog

All notable changes to ct-conventions (formerly the control-toolbox Handbook) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### 🛠 Enhancements

- `SGN3`, in [`rules/signs.md`](rules/signs.md): "signed" means of any real value, with
  examples; the bounds that count are those of the constraint after merging. Origin: the
  solutions of OptimalControlModels.jl 0.4 (control-toolbox/OptimalControlModels.jl#114).
- `SGN4`, in [`rules/signs.md`](rules/signs.md): the term of a two-sided constraint in `H`,
  and the endpoint function `G` of the constraints at given times, with the transversality
  conditions and the jump of the costate. Its "Why" says why an inequality is adjoined
  as `c ≥ 0`.

### ✅ Compatibility

- **No breaking changes**: no sign changes and no rule identifier changes. See
  [BREAKING.md](BREAKING.md).

## [0.15.0] - 2026-11-22

### 🛠 Enhancements

- `SITE19`, in [`rules/site.md`](rules/site.md): every column of a documentation table
  states its alignment (`:---`, `:-:`, `---:`), in the pages, in generated pages and in
  docstrings. Julia's Markdown parser reads a bare `---` as right-aligned, and
  DocumenterVitepress renders it so. Replaces the note "Tables are right-aligned by
  default". Origin: 28 right-aligned tables on OptimalControl.jl
  (control-toolbox/OptimalControl.jl#1063).
- Notes on the VitePress backend: the shared stylesheet
  `control-toolbox.org/assets/css/vitepress-documentation.css` is where a fix for every
  site goes. It now drops the padding of inline math and the outer margins of the
  paragraphs of list items
  (control-toolbox/control-toolbox.github.io#90) and the padding and margin of display
  math (control-toolbox/control-toolbox.github.io#92). The template's padding rule in a
  local `style.css` is then inert.
- `SITE4`, in [`rules/site.md`](rules/site.md): a sibling package resolves against its
  published inventory; its local build is read first only on request, with
  `CT_LOCAL_INVENTORIES=true`, and the build then names that inventory and its version.
  `InterLinks` takes the first source that loads for the whole package, so a stale local
  build shadowed the published inventory. Origin: four `@extref`s of OptimalControl.jl
  broken by old builds of CTModels and CTFlows next to it (#69).

### ✅ Compatibility

- **No breaking changes**: existing rule identifiers unchanged. A package that reads a
  sibling's local build puts it behind `CT_LOCAL_INVENTORIES`; a table written with
  `| --- |` is fixed when its page or docstring is next touched (`SITE19`). See
  [BREAKING.md](BREAKING.md).

## [0.14.0] - 2026-11-14

### 🛠 Enhancements

- `SITE18`, in [`rules/site.md`](rules/site.md): the documentation is built with
  `julia --project=docs docs/make.jl`, the command of CI, and the header of
  `docs/make.jl` gives it. With `--project=.` the root is the active project and shadows
  `docs/` despite the `push!`. Origin: most headers said `--project=.` (#63).
- `MOD3`, in [`rules/modules.md`](rules/modules.md): a user-facing package (`MOD8`) may
  use `import` in one folder, its import layer, named in its `AGENTS.md`:
  `@reexport import Pkg.Sub: sym` for the names it exports, `import Pkg.Sub: sym` for the
  names it binds without exporting them. The folder only binds names, and the guard
  exempts it alone. Origin: OptimalControl.jl's `src/imports/`, which binds names such as
  `OptimalControl.Ipopt` that no allowed `using` form reaches (#62).
- `PERF5`, in [`rules/performance.md`](rules/performance.md): how to write the raw side
  of a wrapper-vs-raw allocation guard, so that the compiler cannot elide on it what the
  wrapper performs: inputs interpolated on both sides, one specialised function for the
  whole sequence, a shared `const` input when the wrapper must copy. Origin: two guards of
  CTModels' `test/suite/meta/test_performance.jl` that measured a comparison artifact
  (#53).

### 📚 Documentation

- [`method.md`](method.md), "Build command": the docs are built with
  `julia --project=docs docs/make.jl`, and `make.jl` appends the package root to
  `LOAD_PATH` — the page said `--project=.` and "prepends", against `SITE18`.

### ✅ Compatibility

- **No breaking changes**: rule identifiers unchanged; `SITE18` asks a package to fix
  one comment line in `docs/make.jl`, `MOD3` only relaxes, and `PERF5` only adds
  guidance. See [BREAKING.md](BREAKING.md).

## [0.13.0] - 2026-11-13

### ✨ New Features

- `CHG6`, in [`rules/changelog.md`](rules/changelog.md): `[Unreleased]` stays in the format
  of `CHG2`, with its counterpart under `## Unreleased` or `## Non-breaking note
  (Unreleased)` in `BREAKING.md`; whoever edits these files, a person or an agent, in any
  pull request, runs `release.jl lint-changelog` (CTActions) and leaves it green. An agent
  fixes the format itself and reports the judgments it made. Origin: the release of
  CTParser 0.9.6, where a section out of order was found, and a format error would have
  given a wrong version without any signal. `CHG2`'s check is now partly tooled.

### 🛠 Enhancements

- `REL6`, in [`rules/release.md`](rules/release.md): the bot takes the comment of a public
  member of the organization, not of a GitHub App. A mention it refuses (an answer without
  a pull request of General) registered nothing and does not count; the text handed to a
  person writes the name with an apostrophe, which they remove before posting. Origin: the
  release of CTParser 0.9.6, where the App's comment was refused and a person posted it
  (CTActions#155).

## [0.12.0] - 2026-11-11

### 🛠 Enhancements

- `MOD8`, in [`rules/modules.md`](rules/modules.md): the top-level rule now depends on
  who loads the package. An internal package (`CTBase`, `CTModels`…) still exports
  nothing at top level; a user-facing package (`OptimalControl`,
  `OptimalControlProblems`…) exports its user API, each name exported by a submodule or
  re-exported from a dependency, and says so in its `AGENTS.md`. This records the
  practice of the user-facing packages, which the rule did not allow.

## [0.11.0] - 2026-11-07

### ✨ New Features

- `SITE13` tightened: `make.jl` takes the deploy decision once, with the preview label
  (`Documenter.deploy_folder(…; push_preview)`), passes it to `MarkdownVitepress` as
  `deploy_decision`, and calls `deploydocs` only when `deploy_decision.all_ok`. Without it,
  DocumenterVitepress decides with `push_preview=true` hard-coded, so every pull request
  without the `documentation push preview` label was built for `previews/PR<n>` and
  announced a deployment that `deploydocs` then refused. Origin:
  [OptimalControlProblems.jl#410](https://github.com/control-toolbox/OptimalControlProblems.jl/issues/410),
  fixed in
  [OptimalControlProblems.jl#411](https://github.com/control-toolbox/OptimalControlProblems.jl/pull/411).

## [0.10.0] - 2026-11-02

### ✨ New Features

- `PERF7`, in [`rules/performance.md`](rules/performance.md): a collection of
  callables on the hot path is stored in a concretely-typed tuple and applied by
  static unrolling (`@generated`), with the measured table of what each shortcut
  actually costs (abstractly-typed vector, plain loop over a heterogeneous
  tuple, tuple recursion past the inference limit). Origin:
  [CTModels.jl#496](https://github.com/control-toolbox/CTModels.jl/issues/496),
  implemented in
  [CTModels.jl#497](https://github.com/control-toolbox/CTModels.jl/pull/497).

## [0.9.0] - 2026-10-23

### ✨ New Features

- `SGN1`–`SGN6`, a new rule file [`rules/signs.md`](rules/signs.md): one sign convention
  for the multipliers of the NLP solvers, the costate and multipliers of the maximum
  principle, and the duals of an optimal control solution
  ([OptimalControl.jl#1014](https://github.com/control-toolbox/OptimalControl.jl/discussions/1014)).
  `min f` and `max -f` have the same multipliers; an inequality has a nonnegative
  multiplier however it is written; equalities and two-sided constraints carry the signed
  `y = μU − μL`; the pseudo-Hamiltonian `p·f + p⁰ℓ + μ·g` is always maximised, with
  `p⁰ = −1` for a minimisation and `+1` for a maximisation; the same constraint has the
  same dual for every kind and every method; a package wrapping NLP solvers tests the
  native convention of each solver and its normalised output separately.

## [0.8.0] - 2026-10-21

### ✨ New Features

- `SITE18`, `docs/make.jl` appends the repository root to `LOAD_PATH` (`push!`, never
  `pushfirst!`), so that `docs/Manifest.toml` wins for shared dependencies. A root that
  comes first broke GPUCompiler (CTSolvers) and the precompilation of an extension on a
  weak dependency (CTFlows). Packages with a `pushfirst!(LOAD_PATH, ...)` in
  `docs/make.jl` switch to `push!`.

## [0.7.1] - 2026-10-19

### 📚 Documentation

- The local clone of the conventions in a package is named `.ct-conventions/` instead of
  `.conventions/`, to match `.ct-agents/`, the clone of
  [ct-agents](https://github.com/control-toolbox/ct-agents) a package pins the same way.
  Rewording only: no rule changes, and no identifier either. A package that bumps to
  `v0.7.1` renames the directory (`mv .conventions .ct-conventions`, or clone again) and
  the entries in its `AGENTS.md`, `.gitignore` and `_typos.toml`; the `grep` of `GEN2` also
  skips `.ct-agents`.

## [0.7.0] - 2026-10-18

### ✨ New Features

- `REL1`–`REL7`, a new rule file [`rules/release.md`](rules/release.md): version
  numbers follow SemVer as Pkg reads it (the leftmost non-zero component is the breaking
  one, so `0.Y.Z` bumps `Y` for a breaking change); a beta takes the `-beta` suffix and
  a triple never used before, and a stable never takes the triple of a beta; a version
  jump in General is allowed only when betas explain it, and approved with
  `[merge approved]`; a stable release resolves from General alone; version, tag,
  registry and GitHub release agree, the notes of a stable covering the changes since
  the previous stable; the registration bot is mentioned exactly once, in one comment
  of the release issue; a release ships a change to what users get (code, `Project.toml`
  or documentation), not tests or CI alone (`REL7`).

## [0.6.0] - 2026-10-18

### ✨ New Features

- `TST8`: every package extension is checked for type piracy and method ambiguities
  (`Aqua.test_all` skips extensions), with the parent package treated as owned and
  by-design piracy listed explicitly. The shared helper is
  `CTBase.DevTools.test_extensions_quality`, provided by the `CTBaseAqua` extension.

## [0.5.2] - 2026-10-18

### ✨ New Features

- `MOD3`: the exact-check guidance now covers both `import` and dotted
  `using Pkg.Sub` forms. Repository guards may use one aggregate assertion, but
  must report every violation with its file path, line number and source text.

## [0.5.1] - 2026-10-15

### 📚 Documentation

- `SITE15`, `SITE16`: the helpers are now in CTBase (≥ 0.30.10),
  `CTBase.DevTools.repl_without_extensions` and `CTBase.DevTools.warnings_without_paths`,
  instead of CTSolvers' `docs/noext.jl` and `docs/doclogs.jl`.

## [0.5.0] - 2026-10-15

### ✨ New Features

- `SITE15`: an error raised because an extension is not loaded is shown from a fresh
  Julia process (`NoExt.repl`), never from `@repl` (the build loads every extension) nor
  as hand-written output; the build fails if the example no longer throws.
- `SITE16`: warnings shown in `@example` blocks carry no build-machine path
  (`DocLogs.run`).
- `SITE17`: a GPU page runs on every build, its device blocks guarded by
  `CUDA.functional()`, with a note that the output depends on the machine; the GPU pass
  of CTActions (`gpu_runner`) republishes it with device output.

### 🛠 Enhancements

- `SITE13` tightened to what the packages do: PR previews are deployed only with the
  `documentation push preview` label (`push_preview` read from
  `DOCUMENTER_PUSH_PREVIEW`), removed when the PR is closed (`DocPreviewCleanup.yml`),
  and `opened` is no longer in the PR `types`. The example showed a hardcoded
  `push_preview=true` and `opened`.

### 📚 Documentation

- Notes on the VitePress backend: tables are right-aligned unless the separator row
  says otherwise; an `@example` block that returns a value does not show what it
  printed.

## [0.4.0] - 2026-10-15

### ✨ New Features

- `GEN2`: one `.markdownlint.json` in every repository, with the reason for each rule
  switched off (`MD013`, `MD033`, `MD046`, `MD051`) or relaxed (`MD024`, siblings only),
  measured on the eight packages. Replaces the `markdownlint-disable MD024` comments of
  the changelogs.

### 🔧 Internal

- `CHG2`: the `CHANGELOG.md` header no longer starts with
  `<!-- markdownlint-disable MD024 -->`; `.markdownlint.json` relaxes `MD024` instead
  (`GEN2`).
- This repository follows `GEN2` (`.markdownlint.json` added, comments removed).

## [0.3.1] - 2026-10-14

### 📚 Documentation

- A package no longer vendors the conventions as a git submodule: `Pkg.add` cannot
  install a package that contains one on Julia 1.10, which blocked a registration of
  CTBase. It pins a tag in `AGENTS.md` and reads a git-ignored clone in `.conventions/`
  ([Using the conventions in a package](README.md#using-the-conventions-in-a-package)).

### 🔧 Internal

- Releases are automatic: merging a release PR (a new `## [X.Y.Z]` section in this
  changelog) tags the merge commit and creates the GitHub release.

## [0.3.0] - 2026-10-14

### ✨ New Features

- `SITE14`: dependencies in `docs/package.json` are pinned to exact versions. A caret
  range let `@nolebase/vitepress-plugin-enhanced-readabilities@2.21.x` (peer
  `vitepress@^2`) break `npm install` in every package's documentation build.

## [0.2.0] - 2026-10-13

The Handbook becomes **ct-conventions**: coding conventions only, one identifier per
rule. Everything else moves to the repository it describes.

### 💥 Breaking Changes

#### Rules carry identifiers; `philosophy/` becomes `rules/`

- Every rule now has a stable identifier (`MOD3`, `EXC1`, `SITE12`, …), a **Why**
  paragraph and a **Check** line stating how far a tool can verify it (`exact`,
  `heuristic`, `signal`, `judgment`). Cite rules by identifier from now on.
- `philosophy/*.md` move to `rules/*.md`: `modules.md` (`MOD`), `types.md` (`TYP`, was
  `types-traits-interfaces.md`), `dimension.md` (`DIM`, was `dimension-and-shape.md`),
  `exceptions.md` (`EXC`), `performance.md` (`PERF`), `docstrings.md` (`DOC`),
  `testing.md` (`TST`), `site.md` (`SITE`, was `documentation.md`), `changelog.md`
  (`CHG`).
- The meaning of the rules is unchanged, with the exceptions listed under 🐛 and ✨.

#### Files moved out of the repository

- `PHILOSOPHY.md` → the principles on one page in [`README.md`](README.md).
- `RULES.md` → [`method.md`](method.md) for procedures; agent behavior to
  [`ct-agents`](https://github.com/control-toolbox/ct-agents).
- `PLAN.md` → [`plan-template.md`](plan-template.md).
- `WORKFLOWS.md` → `CTActions/docs/WORKFLOWS.md`.
- `LOCAL-REGISTRY.md` → `ct-registry/RELEASING.md`.
- `VITEPRESS-DOC.md` → rules `SITE10`–`SITE13` and backend notes in
  [`rules/site.md`](rules/site.md); migration recipe to `ct-agents`.

`PHILOSOPHY.md`, `RULES.md`, `PLAN.md`, `WORKFLOWS.md` and `VITEPRESS-DOC.md` remain as
redirects until the next release. The full correspondence table is in
[BREAKING.md](BREAKING.md).

### ✨ New Features

- [`GEN1`](rules/general.md#gen1--english-everywhere) — English everywhere: code,
  docs, commits, issues, PRs, plans and agent reports. The only new rule.
- `SITE10`–`SITE13` — conventions that lived in the VitePress migration guide become
  rules: explicit `ext_dir` and cleanup in `with_api_reference`, code annotations,
  plots as SVG, stable-tag deployment with a guarded `deploydocs`.
- The README states how to pin the conventions version in plans, reviews and agent
  reports, and versions the repository on rule identifiers.

### 🐛 Bug Fixes

- `TYP3`: the wrong and right `where` examples were identical; the wrong one now names
  `TD` without its bound, as its comment says.
- `SITE12`: the SVG example used `import CairoMakie`, contradicting `MOD3`; it now uses
  `using CairoMakie: CairoMakie`, which avoids the same name collision.
- The "Canonical api_reference.jl structure" section of the VitePress guide (one page
  per module, no Internals page) is dropped: no package follows it, and it contradicted
  the pattern in force, now `SITE2`.
- `plan-template.md` branches off `main` (not `develop`) and uses plain `git` instead
  of harness-specific tools.

### 📚 Documentation

- The VitePress guide gains a note on packages without a logo or favicon — delete the
  two `REPLACE_ME_DOCUMENTER_VITEPRESS` placeholders from `config.mts` to silence the
  DocumenterVitepress warnings; the output is unchanged. Now in the backend notes of
  [`rules/site.md`](rules/site.md).

### ✅ Compatibility

- **Breaking**: files renamed, moved or removed, and rules now cited by identifier.
  See [BREAKING.md](BREAKING.md) for the correspondence table and the migration.

## [0.1.0] - 2026-10-13 — baseline

This is the reference version. No changelog was maintained before this point;
use `git log` for earlier history (earlier states are tagged `v2026.04.11` and
`v2026.07.27`). Breaking changes from this version onward are tracked in
[BREAKING.md](BREAKING.md).

### 📚 Documentation

- Code philosophy ([`PHILOSOPHY.md`](PHILOSOPHY.md) and `philosophy/`),
  operational rules ([`RULES.md`](RULES.md)), plan template ([`PLAN.md`](PLAN.md)),
  CI/CD workflows ([`WORKFLOWS.md`](WORKFLOWS.md)), local registry guide
  (`LOCAL-REGISTRY.md`) and VitePress documentation guide
  ([`VITEPRESS-DOC.md`](VITEPRESS-DOC.md)).
- The experimental `ai-agents/` directory and its workflow documentation are removed.

### ✅ Compatibility

- **No breaking changes**: baseline release. See [BREAKING.md](BREAKING.md).
