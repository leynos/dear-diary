# Developer guide

This guide covers release automation and local validation for contributors.

## Build configuration

The workspace uses the pinned Nightly toolchain declared in
`rust-toolchain.toml`. Nightly is required for the Rust 2024 edition and for
the parallel `rustc` frontend.

Development, test, lint, and typecheck builds run on the repository's build
standard, which `.cargo/config.toml` carries and the Makefile composes into the
`RUSTFLAGS` its recipes assign:

- `-Zthreads=8`, the parallel `rustc` frontend, on every platform.
- The `mold` linker on Linux, driven through `clang`.

The pinned toolchain must include these Rust components:

- `rustfmt`
- `clippy`

Install or repair the pinned toolchain using `rust-toolchain.toml` as the
channel source of truth:

```bash
rustup toolchain install
```

### Cranelift exception

Cranelift is not the development-profile codegen backend here, although Weaver
and Gauss use it. It links this workspace only without the parallel frontend:
under `-Zthreads=8` the link fails with undefined `aws_lc_0_45_0_*` symbols from
`aws-lc-sys`. The build standard requires `-Zthreads=8`, and Cranelift is kept
only where the full suite passes, so the backend is dropped rather than the
frontend flag. The pin lives in `rust-toolchain.toml`, which Dependabot checks
daily and may open a pull request for a newer nightly. The link failure was
re-measured on 2026-11-07 on `nightly-2026-11-06`: `cargo test --no-run` under
Cranelift with `-Zthreads=8` and `mold` still stops on undefined
`aws_lc_0_45_0_*` symbols. The fuller evidence below was measured on
2026-09-29, on the nightly pinned then, and kept with the pull request that
adopted the standard:

- Cranelift with `-Zthreads=8` fails to link, in two separate runs.
- Cranelift alone links.
- LLVM with `-Zthreads=8` links.

`scripts/tests/test_build_configuration.py` fails if a `codegen-backend` key or
the Cranelift component returns to the configuration. Revisit the exception when
`aws-lc-sys` links under Cranelift with the parallel frontend.

### Development build footprint

The development profile sets `incremental = false` and `debug = 0` in the root
`Cargo.toml`, so a dev build keeps no incremental state or debug information.
To debug, set `CARGO_PROFILE_DEV_DEBUG=true`; to rebuild incrementally, set
`CARGO_INCREMENTAL=1` (unset any `sccache` wrapper first, which refuses
incremental builds). `.cargo/config.toml` also sets
`[unstable] embed-metadata = false`, the native Cargo key for nightlies from
2026-07-31, so Cargo coordinates metadata output itself. No raw rustc metadata
flags are used, and the pin is not moved to suit the key.
`scripts/tests/test_build_configuration.py` holds all three settings and proves
them, with both overrides, at the Cargo boundary.

`make lint` first runs `make interrogate`, the Python docstring gate: it needs
`uv`, runs interrogate 1.7.0 at `--fail-under 100` with `-vv` over
`_act_support.py`, `conftest.py`, `scripts` and `tests`, and fails on any
`MISSED` row because interrogate rounds its percentage to one decimal. It then
runs Rustdoc, Clippy, and Whitaker. Install Whitaker through the versioned
installer from crates.io before running the full lint target locally (CI pins
the same installer version through the `WHITAKER_INSTALLER_VERSION` environment
variable in `.github/workflows/ci.yml`; the suite itself follows the rolling
Whitaker release):

```bash
cargo install --locked whitaker-installer --version 0.2.6
whitaker-installer
```

Whitaker is a Dylint-based lint suite used to catch architectural and code
health regressions that Clippy does not cover. In this workspace it enforces
rules such as module-level documentation, no panicking `expect` calls outside
recognized test bodies, and Bumpy Road complexity checks. Those checks make the
lint target a maintainability gate, not only a syntax or style gate.

The complexity checks are intentionally active for configuration code. When
Whitaker identifies clustered branching, prefer extracting named helpers that
preserve explicit fallibility and dependency injection boundaries. For example,
collection-name interpolation keeps git access behind `GitContext`, while the
remote URL parser owns URL-shape decisions. This keeps configuration loading
testable without allowing startup parsing logic to grow into a single
multi-purpose function.

Cognitive complexity is not gated by Clippy. Clippy's `cognitive_complexity`
scores code after macro expansion, so it counts branching a macro generated,
and neither `Cargo.toml` nor `clippy.toml` enables it. Whitaker's experimental
`macro_aware_cognitive_complexity` gates it at `max_complexity = 9`,
CodeScene's ceiling. `dylint.toml` opts in with
`[whitaker] experimental = ["macro_aware_cognitive_complexity"]`. Fix a finding
by extracting named helpers, never by raising the threshold.

The architectural decision is recorded in
[`docs/adrs/adr-0001-whitaker-lint-contract.md`](adrs/adr-0001-whitaker-lint-contract.md).

### Spelling policy

The lint and Markdown gates enforce British English with Oxford `-ize`
conventions through `make spelling`, which runs a pinned
[`typos-config-builder`](https://github.com/leynos/typos-config-builder) gate.
The gate regenerates `typos.toml` from the live shared estate dictionary and the
`typos.local.toml` overlay on every run, checks maintained Markdown with its
own pinned `typos` binary, and applies the shared phrase corrections that
`typos` cannot express. Because the dictionary is live, `typos.toml` is never
drift-checked in continuous integration (CI); the tracked copy is only a record
of the last generated policy.

`TYPOS_CONFIG_BUILDER_VERSION` in the `Makefile` pins the
`typos-config-builder` release the gate runs (currently `v0.1.3`). Raise it
together with the regenerated `typos.toml`, never on its own.

Add repository-only proper names or quoted upstream terms to
`typos.local.toml`; never edit generated entries in `typos.toml` by hand.

Linux `x86_64-unknown-linux-gnu` builds link through `clang` with `mold`:

```toml
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-Zthreads=8", "-Clink-arg=-fuse-ld=mold"]
```

Install `clang` and `mold` before running local Linux builds that use that host
target. In GitHub Actions, the CI and release workflows install them through the
`setup-rust` action's `install-mold` and `install-clang-lld` inputs, which
install the packages on Linux, fail the job unless `clang`, `ld.lld` and `mold`
resolve on `PATH`, and skip with a notice elsewhere. No workflow carries a
hand-rolled `apt-get` step, and the inputs set no linker flag, so
`.cargo/config.toml` still chooses the linker. `lld` is newly installed here;
nothing selects it.

### CI and coverage

CI measures Rust coverage with the shared `generate-coverage` action. Coverage
is a measurement, so it stays outside the build standard: the action assigns
its own `RUSTFLAGS` without `-Zthreads=8` or `mold`, and `cargo-llvm-cov`
relies on LLVM coverage instrumentation.

Keep that LLVM instrumentation carve-out inside the shared coverage action. Do
not add a workflow-level or step-level `CARGO_PROFILE_DEV_CODEGEN_BACKEND=llvm`
override: that environment can leak into tool installation before coverage
starts.

Any change to `.cargo/config.toml`, `rust-toolchain.toml`, or the build-related
GitHub Actions wiring must include script-test coverage that verifies the
configuration contract. At minimum, tests should cover the selected codegen
absence of a codegen backend, the Linux linker settings, guarded CI
installation of the linkers through `setup-rust`, and the coverage action
carve-out.

## Testing configuration loading

`Settings::from_env_with_git` reads the process environment, and every other
path reads through `Settings::from_lookup_with_git`, which takes a closure that
resolves a variable by name and returns `None` when it is unset or not valid
Unicode. This is the narrow closure seam that `AGENTS.md` permits where a trait
object would be disproportionate; `process_lookup` is its production
composition root and goes through `ortho_config::ProcessEnv`. Tests build a
closed `ortho_config::MapEnv` and pass a closure over it, so no test writes the
process environment and the cases run concurrently
(`crates/dear-diary-config/src/settings_tests.rs`). `clippy.toml` disallows
`std::env::set_var`, `remove_var` and `std::env::set_current_dir`, so a test
cannot mutate the process instead. A new configuration variable gets a case
there for its default, its override and, for a parsed value, its invalid form.

The production path through the real process environment is covered at the
binary boundary: `crates/dear-diary/tests/config_environment_tests.rs` runs the
generated `dear-diary` binary through `assert_cmd` with a child environment
(`env` and `env_remove`, which change nothing in the test process, and
`GIT_CEILING_DIRECTORIES` so interpolation sees only a bare directory) and
checks the configuration errors it reports, including a non-Unicode value
reading as absent. Each case stops at the configuration step, so none needs a
Qdrant server.

## Release workflow

The release workflow is defined in `.github/workflows/release.yml`. It runs
when a tag matching `v<major>.<minor>.<patch>` is pushed.

The workflow builds the `dear-diary` binary package for the configured target
matrix. Linux GNU release targets also produce `cargo-binstall` archives whose
names match the `[package.metadata.binstall]` configuration in
`crates/dear-diary/Cargo.toml`.

The release job declares `contents: write` because it creates or updates the
GitHub release and uploads release assets. Asset uploads use `--clobber` so a
rerun replaces existing files instead of failing on duplicates.

The shared-actions adoption is tracked in
[`docs/execplans/shared-actions-binstall-support.md`](execplans/shared-actions-binstall-support.md).
Consult that ExecPlan before changing release staging, artefact names,
checksum sidecars, or the cargo-binstall archive contract.

## Release helper script

Release version checks live in `scripts/release_version.py` and are exposed by
`scripts/release_support.py verify-version`. Artefact copying, checksum
creation, and cargo-binstall archive generation are delegated to the pinned
`leynos/shared-actions/.github/actions/stage-release-artefacts` composite
action. Its local configuration is `.github/release-staging.toml`.

Keep project-specific checks in scripts and shared release staging in the
shared action. This keeps version validation testable inside this repository
while avoiding bespoke packaging code that must be maintained in every
consumer. Release automation also pins external Git references rather than
using floating tags; for example, the workflow installs `cross` from a fixed
revision and calls shared actions at a fixed commit so reruns use the same
source.

Python release automation follows
[`docs/scripting-standards.md`](scripting-standards.md):

- `uv` executes the script with its declared Python dependencies.
- Cyclopts maps `INPUT_*` workflow environment variables to typed parameters.
- New automation that executes external commands uses `cuprum` rather than
  `subprocess`, `os.system`, or legacy `plumbum` helpers.
- Pure helper functions handle version resolution and tag validation.

Run the script tests with:

```bash
make test-scripts
```

The tests verify workspace-inherited Cargo versions, tag/version matching,
Cyclopts environment mapping, GitHub Actions upload wiring, shared staging
configuration, cargo-binstall metadata, archive layout, and checksum manifests
that contain only asset basenames. Snapshot tests pin the command output shape
for the release helper commands.

GitHub Actions installs `uv` with `astral-sh/setup-uv` before running the
release helper. The helper targets Python 3.13, matching the repository
scripting standards for new automation.

Run the act-backed release workflow harness with:

```bash
make test-workflow
```

This validates the release workflow graph and exercises the shared staging
configuration against a dummy Linux release binary. The harness follows
[`docs/local-validation-of-github-actions-with-act-and-pytest.md`](local-validation-of-github-actions-with-act-and-pytest.md):
drive `act` from `pytest`, capture uploaded artefacts through the artefact
server, and assert on structured logs and files as a black-box workflow test.

## Release artefacts

Each matrix build writes artefacts under `artifacts/<os>-<arch>`. The uploaded
binary uses the package-name-based pattern `dear-diary-<os>-<arch>`.

For Linux GNU `cargo-binstall` targets, the shared staging action also creates:

```plaintext
dear-diary-<version>-<target>.tar.gz
dear-diary-<version>-<target>.tar.gz.sha256
```

The archive contains the `dear-diary` executable at the archive root. Checksum
files contain only the asset basename, so downstream users can run
`sha256sum -c` from the download directory.

## CodeScene coverage and the CV-005 contract

Main owns coverage publication (estate rule CV-005). A pull request measures
coverage for its own ratchet check only, in the `build-test` job of `ci.yml`
(`with-ratchet: 'true'`, `publish-artefact: 'false'`); it never contacts
CodeScene. `.github/workflows/coverage-main.yml` runs on every push to `main`
in the `codescene` environment, generates coverage again and uploads it with
`mode: upload`, guarded on `github.ref == 'refs/heads/main'` alone. The token
reaches the uploader only through its `access-token` input, never an `env`.
When the repository has no `CS_ACCESS_TOKEN` (no CodeScene project yet) the
uploader records a `CodeScene upload skipped` notice and a step-summary line
and the run still succeeds.

`make test-workflow-contracts` checks that shape. It runs the shared
`cv005-contracts check --repository .` from the commit named by
`CV005_CONTRACTS_REF` in the `Makefile` (a bump of that pin is a reviewed
change, never a silent upgrade), then the local wiring tests in
`tests/workflow_contracts`. It needs `uv`, Python 3.13 for the checker, and
`pytest` and `pyyaml`, which `uv run --with` supplies. Both runs go through
`UV` and `UV_ENV`, so a `uv` outside `PATH` can be injected. `make all` and CI
run the target; `.github/cv005.toml` holds the repository name and nothing
else. A Dependabot pull request merged by the automerge workflow fires no push
event, so that merge publishes nothing until the next push to `main`
(shared-actions #518 tracks the fix).

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the concordat canon; do not edit
it). The base ignores Helm chart templates (`**/charts/**/templates/`), so a
tracked file there is passed to yamllint but not checked, and a local `ignore`
in `.yamllint.yml` replaces that entry rather than adding to it. Run it from
the repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.

## Mutation testing

`.github/workflows/mutation-testing.yml` runs cargo-mutants daily over what
changed, and over everything when started by hand, through the shared
`shared-actions` workflow. It is informational: a surviving mutant points at a
test gap and blocks nothing.

## Running uv through the helper

Every `uv` call in the Makefile goes through `scripts/uv_gate.py`, a copy of
the helper in
[shared-actions](https://github.com/leynos/shared-actions/tree/main/uv_gate),
with one exception, which does not use the helper: the spelling baseline
requires typos-config-builder at a release tag to be called directly. The
helper cleans the environment, uses the global uv cache, runs offline first,
and goes online at most once, only when uv proves a cache entry, a managed
Python or a Git source is missing. The copy is vendored byte for byte and is
never edited in place: the concordat `uv-gate-baseline` rule audits its digest,
so the repository's file-length and scripting-stack conventions do not apply to
it. A caller's `UV=/path/to/uv` is honoured by putting that uv's directory on
`PATH`, so the executable must be named `uv`. A Git-sourced tool that is not
cached yet needs uv 0.11.28 or newer; with an older uv, running the tool once
with `uvx` warms the cache.
