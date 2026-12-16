# AGENTS

<!-- Template note (delete after adoption): replace every {{PLACEHOLDER}},
keep only sections that apply to this project, and fill "Project specifics"
at the end with this project's own rules. Exception: deleting the Coverage
section or its settings requires an explicit opt-out with a reason recorded
in "Project specifics" (see ## Coverage) — never a silent removal. Values
that live in config files
(global.json, Directory.Build.props) are referenced, not restated, so this
file cannot go stale against them. -->

## Build & toolchain
- The SDK is pinned in `global.json` (`rollForward: latestFeature`) — that file is the source of truth for the version; do not restate it here.
- Central Package Management: reference packages as `<PackageReference Include="X" />` (no `Version`); add/update the version in `Directory.Packages.props`.
- `TreatWarningsAsErrors=true` for every project and configuration — nullable and analyzer warnings fail the build. Fix them or suppress explicitly via `NoWarn`, never leave them to rot.
- `Directory.Build.props` redirects build output into per-host-OS dirs: `bin/<linux|windows|osx>/`, `obj/<linux|windows|osx>/`, so WSL and Windows builds coexist. Look there for artifacts; there is no shared `obj/`.
- Published libraries multi-target `{{SUPPORTED_TFMS}}` (property `SupportedTargetFrameworks` in the root `Directory.Build.props`); non-shipped projects (`tests/`, `benchmarks/`, `examples/`) use the single host TFM `{{HOST_TFM}}` (`HostTargetFramework`). A project outside those areas declares its own `TargetFramework`.
- If the repo has a BenchmarkDotNet app (`benchmarks/`), run it with `dotnet run --project <benchmark-project> -c Release -- --filter *<BenchmarkName>*`.

## Searching text (ignore-aware only)
- Use the C# language server (LSP), when available, to resolve symbols and find references before renames or signature changes. Use text search as well for config keys, docs, and other references outside the C# symbol graph.
- Plain text is searched with ignore-aware tools only: the built-in `grep` (ripgrep), `rg`, or — cheapest — `git grep` (tracked files only), scoped to sources: `rg -n --glob '*.cs' '<literal>' src tests` or `git grep -n '<literal>' -- 'src/**' 'tests/**'`.
- Shell `grep -r` / `grep -rn` / `grep -R` / `find` over the tree is the thing to avoid: they ignore `.gitignore` and walk `bin/`, `obj/` and `TestResults/` — on a built worktree that is ~1 GB of artifacts to find a few MB of sources. Search hygiene, not style.

## .NET skills routing

The host ships a large on-demand .NET skills pack. Never load the whole pack: match the task signal below and load only the named skills for the step. This table is canonical. A registered skill loads with the `skill` tool; otherwise read it directly from the pack: `~/.config/opencode/skills-deepseek/<name>/SKILL.md` (host-specific path — adjust). When the signal is unclear, load `dotnet-advisor` (the pack's router) and let it route.

| Task signal | Skills |
|---|---|
| C# correctness and style: nullability, modern patterns, code smells, formatting | `modern-csharp-coding-standards`, `dotnet-csharp-modern-patterns`, `dotnet-csharp-code-smells`, `dotnet-editorconfig`, `dotnet-csharp-nullable-reference-types` |
| async/await, streaming, channels, pipes | `dotnet-csharp-async-patterns`, `dotnet-channels`, `dotnet-io-pipelines` |
| SQL translation, LINQ → SQL, joins/CTE/projections/DML, provider dialects, JSON | `dotnet-linq-optimization`, `database-performance`, `dotnet-data-access-strategy`, `serialization` |
| EF Core bridge only | `efcore-patterns`, `dotnet-efcore-architecture`, `optimizing-ef-core-queries` |
| Perf, allocations, benchmarks, GC, profiling | `analyzing-dotnet-performance`, `microbenchmarking`, `dotnet-benchmarkdotnet`, `dotnet-gc-memory`, `dotnet-performance-patterns`, `dotnet-profiling` |
| Native AOT, `PublishAot`, IL2xxx/IL3xxx, trimming, dynamic code/reflection | `dotnet-trimming`, `dotnet-aot-compat`, `dotnet-native-aot`, `dotnet-aot-architecture`, `dotnet-add-analyzers` |
| Source generators, Roslyn analyzers | `dotnet-csharp-source-generators`, `dotnet-roslyn-analyzers` |
| Public API surface, compatibility, versioning | `dotnet-api-surface-validation`, `dotnet-library-api-compat`, `dotnet-api-versioning` |
| Tests: unit, integration, coverage | `dotnet-xunit`, `dotnet-testing-strategy`, `dotnet-test-quality`, `dotnet-integration-testing`, `testcontainers`, `snapshot-testing` |
| CI/CD, releases | `dotnet-gha-patterns`, `dotnet-add-ci`, `dotnet-release-management` |
| Docs, diagrams | `dotnet-xml-docs`, `dotnet-mermaid-diagrams`, `dotnet-documentation-strategy` |
| Security, crypto, secrets | `dotnet-security-owasp`, `dotnet-cryptography`, `dotnet-secrets-management` |

## Conventions
- Declare at most one type per C# source file (class, interface, struct, record, enum, or delegate), including nested types.
- An oversized type may be split across files with `partial`. Treat the need to split it as a design smell: check whether it has too many responsibilities (a God Object) or whether individual methods are too long. Refactor those issues when found.
- Source folders: aim for 5–7 source files directly per folder, with a hard maximum of 10 — in `src/**` and `tests/**` alike. Split larger folders into cohesive subfolders by responsibility; folders with fewer than 5 files are fine. A move only changes the folder: namespaces and the public API stay unchanged.
- Async naming: use the `Async` suffix only when a method has a synchronous twin. A lone async method keeps the plain name.
- Do not pass a method call's result directly as an argument to another method. Assign the result to a descriptively named local variable first, then pass that variable: `var data = Load();` followed by `Save(data);` instead of `Save(Load());`.
- Public API changes are extend-only (no removed/changed members, no new required parameters).
- Follow `.editorconfig` for formatting and `.gitattributes` for checkout line endings: CRLF by default, LF for Unix shell scripts. Preserve path-specific exceptions and never mix line endings in one file.

## Tests
- Run unit tests with `dotnet test tests/<project> -c Debug`; focus one test with `--filter "FullyQualifiedName~<TestName>"`. With xUnit v3 native filters also work: `dotnet run --project tests/<project> -c Debug -- -class <Namespace.ClassName>` (`-method`, `-namespace`, `-trait`).
- Test stack is mandatory: xUnit 4.0 on Microsoft Testing Platform (MTP v2). `global.json` selects the MTP runner, so test projects are executables (`<OutputType>Exe</OutputType>`; `<TestingPlatformDotnetTestSupport>true</TestingPlatformDotnetTestSupport>` on SDK < 10) referencing `xunit.v3.mtp-v2`, `Microsoft.Testing.Platform` and `coverlet.MTP`, with versions pinned only in `Directory.Packages.props`. Do not add VSTest packages (`Microsoft.NET.Test.Sdk`, `xunit.runner.visualstudio`): VSTest data collectors do not work under the MTP runner.
- Prefer integration tests over unit tests with fakes/mocks whenever the behaviour under test involves an external system (database, provider, protocol, service): exercise the real dependency live, because a fake proves the fake's assumptions rather than real behaviour. Unit tests remain for logic with no external dependency.
- A test that needs a live dependency (database, container, service) is an integration test and exercises that real dependency; a test that needs none is a unit test and belongs in the matching unit project. Keep the two kinds in separate projects so skips and fixtures stay honest.
- Changes that affect external-system behaviour (SQL generation, providers, protocols) require live evidence from the affected integration group before claiming it passed; a skipped group is not evidence the group passed.
- For changes to SQL repositories, query-to-DTO mapping, shard routing, or DI wiring for infrastructure, add or update integration tests for the affected path. A successful build and mock-only unit tests do not verify that wiring or runtime behaviour.
- Run the relevant unit tests locally. Record the approved environment, prerequisites, and command for live integration tests in "Project specifics". If local runs require approval or the suite is CI-only, follow that policy and report the integration result as unverified until run evidence is available.
- Assertion style is project policy: fix it in "Project specifics" below (library, allowed `Assert.*` exceptions) and enforce it there, not by convention drift.

## Coverage
- Coverage measurement is part of the template, not an opt-in extra: the gate settings in `Directory.Build.props` collect Cobertura coverage via `coverlet.MTP` on an explicit gate run, and the threshold placeholder `{{COVERAGE_THRESHOLD}}` is a project value like every other `{{...}}` placeholder. Adoption is incomplete until the coverage decision is recorded in "Project specifics" — either a threshold set from a measured baseline (below) with the gate wired into CI/release, or an explicit opt-out with a reason, recorded there, and the gate settings consciously removed or disabled. Silently deleting this section or its settings, or copying the template with no measurement at all, is a non-choice and must be flagged in review.
- Measure the baseline first, on the full unit suite with no narrowing filter: `dotnet test tests/<project> -c Debug -- --coverlet --coverlet-output-format cobertura --coverlet-file-prefix <ProjectName>`. Read the line/branch percentages from the generated `TestResults/<ProjectName>.coverage.cobertura.*.xml` and record in "Project specifics": date/commit, assemblies in the denominator, line %, branch %, configuration and test selection. Percentages without that context are not comparable later.
- Set `{{COVERAGE_THRESHOLD}}` in `Directory.Build.props` to a single total percentage (0–100) for line+branch at or below the baseline percentages (round down; collector-internal branch totals can differ from the Cobertura branch-rate, so verify), then prove it: one gate run on the unmodified baseline tree must pass. Gate run (full unit suite only, never a narrowed selection): `dotnet test tests/<project> -c Debug -p:CoverageGate=true`; exit code 14 means a threshold was not met. Plain `dotnet test` runs do not collect coverage unless this flag is passed.
- The template gate applies one threshold to line and branch (`total` statistic). A project that needs separate line/branch thresholds extends the gate with its own external report comparison and records the commands and values in "Project specifics" — the baseline/decision requirements above still apply. Lowering `{{COVERAGE_THRESHOLD}}` after adoption requires a recorded reason; raising it is a normal ratchet as coverage grows.
- Only product assemblies belong in the denominator (test assemblies are excluded by the `coverlet.MTP` default). `[ExcludeFromCodeCoverage]` is for code that cannot be executed by design, never to inflate the percentage: reachable guard/early-return code stays measured.
- A narrow local fix does not run this gate unless its already-declared acceptance scope requires it; the gate belongs to the full suite in CI/release (hard-fail on the main branch if the project's CI distinguishes). For required comparisons record the exact candidate, baseline, denominator, configuration and test selection, and establish comparability before interpreting any delta.

## Git
- Create Git worktrees only in persistent directories that survive restarts. Never use temporary storage such as `/tmp` (including `/tmp/opencode`) for a worktree.
- The user pushes; `git push` stays with them.
- No commits unless explicitly asked — including in separate git worktrees.
- No merges and no merge commits unless explicitly asked: `git merge` inherently requires commits, so patch is the default integration mechanism. (Exception: a cycle explicitly started with auto-commit permission may commit/merge inside its own worktree.)
- Worktrees integrate by **patch, not commits**: in each worktree produce a diff (`git diff <base> > /tmp/<name>.patch`, or `git diff` for uncommitted changes), apply it into the target tree (`git apply` / `patch`), and leave the result uncommitted for the user to review.

## Docs
- If the project keeps a domain glossary (`CONTEXT.md`), use its terms in code and docs. Keep runtime setup and architecture in their own docs and link to them from "Project specifics".
- When a behaviour change affects a documented flow, update the relevant diagram or walkthrough with the code. Regenerate checked-in generated code from its source (such as a schema or contract), rather than editing generated files by hand.
- Generated documentation output (`docs/api/`, `docs/_site/`) is gitignored and rebuilt by CI/user — agents verify documentation by reading and searching `docs/**` and by checking links, anchors and `toc.yml` text; broken xrefs surface in CI. Do not run heavy doc-generation tools on your own initiative unless this project's "Project specifics" says otherwise.
- Renaming a public type or method requires updating all documentation trees (prose, samples, source paths, curated API reference) in the same change. Search every docs tree for the old name first (`rg -n "<old-name>" docs`, or `git grep`).
- Moving a guide page into a separate section (or deleting one) leaves a gap in a numbered page series: renumber the remaining pages consecutively and update every link and `toc.yml` entry in the same change — never leave a hole.
- Internal specs are not public documentation: no links from published pages to internal spec directories. Keep the reasoning inline or point to a public page.

## Project specifics

<!-- Fill in: project layout map (where the engine, adapters, tests and
tools live, with file:line anchors), domain invariants an agent must not
break, test-project roles, the coverage decision (measured baseline with
denominator/configuration/selection, threshold value, gate command and when
it is required in CI — or an explicit opt-out with a reason; see ## Coverage),
assertion style, tracker/milestone rules, and links to the domain glossary,
architecture, and local setup docs. Record integration-test prerequisites,
the run command, and whether runs are local, approval-only, or CI-only.
For generated code, record the source, generated paths, and regeneration
command. Project rules here override the generic sections above. -->
- TODO(project): layout, invariants, test roles, gates, assertion style.
