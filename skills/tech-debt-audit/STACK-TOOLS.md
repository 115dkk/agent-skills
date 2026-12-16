# Stack tooling

Detect the stack from the manifests and run the matching tools, in parallel when you can. Fold their output into findings with `file:line` citations; a tool's warning is evidence for a finding, not a finding by itself.

If a tool is not installed, note it in the report header and move on rather than blocking. Never install anything system-wide. A quick user-local install (`pip install --user lizard`, `cargo install cargo-machete`) is fine when the session has network access; in CI mode, prefer what the workflow provisioned.

## TypeScript / JavaScript

`npm audit`, `npx knip` (dead exports), `npx madge --circular <src>` (circular dependencies), `npx depcheck` (unused dependencies), `tsc --noEmit` (type drift).

## Python

`pip-audit`, `ruff check`, `vulture` (dead code), `pydeps --show-cycles`, `mypy --strict` (type drift). `ruff check --select UP` (the pyupgrade rules) finds idioms older than the project's Python; it takes its target version from `requires-python` unless the ruff configuration sets one.

## Rust

`cargo audit`, `cargo machete` (unused dependencies), `cargo udeps` (needs a nightly toolchain; skip it when there is none), `cargo clippy --all-targets -- -W clippy::pedantic`, and `cargo deny check` when the repository has a `deny.toml`. Check where `unsafe` lives against the repository's own rules (workspace lints, `-sys` crate conventions). Clippy reads `rust-version` as the minimum supported version and holds back lints that need a newer compiler, so the pedantic run already covers idioms older than the toolchain.

## Go

`govulncheck ./...`, `go vet ./...`, `staticcheck ./...`, `golangci-lint run`.

With Go 1.26 or later, `go fix -diff ./...` shows what the modernizers would change, offering only what the module's `go` directive allows. Without `-diff` it rewrites files in place, which an audit must not do. Before 1.26, `go fix` is the old command without modernizers; skip it.

## C / C++

- `cppcheck --enable=warning,style,performance,portability --inline-suppr -q <source dirs>`.
- `clang-tidy` through `run-clang-tidy -p <build dir>`, only when a `compile_commands.json` exists. Do not guess compile flags; without the database the results are noise.
- `run-clang-tidy -p <build dir> -checks='-*,modernize-*,-modernize-use-trailing-return-type,-modernize-use-auto'`, under the same condition, finds idioms older than the standard. It takes the standard from the compilation database, so it suggests only what that standard has. The two checks left out are style choices, not the language level.
- Visual Studio projects: `msbuild <project> /p:RunCodeAnalysis=true` runs MSVC code analysis with the project's own settings. Build one project at a time rather than the whole solution.
- `lizard -w -C 15 -L 150 <source dirs>` for functions over the cyclomatic-complexity and length thresholds. Raise the thresholds if the codebase's baseline is higher, and say so.
- Native plugin or library hosts: also check that every foreign callback and every pointer handed back by foreign code is validated where it enters, which no tool here does for you.

## Declared language level

Dimension 10 measures old idioms against the level the project declares, not the newest standard.

| Stack | Where the level is declared |
|---|---|
| C / C++ | `CMAKE_CXX_STANDARD`, `target_compile_features(<target> ... cxx_std_20)` or a target's `CXX_STANDARD` property in `CMakeLists.txt`; `<LanguageStandard>` in `*.vcxproj`; `cpp_std` in `meson.build`; `-std=` in `compile_commands.json` or the Makefile |
| Python | `requires-python` in `pyproject.toml`, `python_requires` in `setup.cfg` or `setup.py` |
| TypeScript / JavaScript | `target` and `lib` in `tsconfig.json`, `engines.node` in `package.json`, the `browserslist` entry |
| Rust | `edition` and `rust-version` in `Cargo.toml` |
| Go | the `go` directive in `go.mod` |
| C# | `<LangVersion>` and `<TargetFramework>` in `*.csproj` |
| Java / Kotlin | `maven.compiler.release` in Maven; `toolchain`, `release` or `jvmTarget` in Gradle |

Then read which compilers actually build the code: the CI matrix, toolchain files (`rust-toolchain.toml`, `.python-version`, `.nvmrc`) and the versions given to setup actions. A feature counts as available only when the declared level has it and every one of those compilers implements it. Targets can declare different levels (a library built as C++17 for its consumers next to an application in C++20); judge each file against the level of the target that builds it.

## Analyzers the project already runs

Read the CI configuration for analyzers that already run (CodeQL, sanitizer jobs, clippy or clang-tidy settings, fuzzers). When the session can reach their latest results (for example `gh api repos/<owner>/<repo>/code-scanning/alerts` with the right permission), use those instead of re-deriving them, and cite the alert next to the code location. Do not report an alert the project has dismissed with a reason unless the code it covers has changed.
