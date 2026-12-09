# AGENTS

<!-- Template note (delete after adoption): replace every {{PLACEHOLDER}},
keep only sections that apply to this project, and fill "Project specifics"
at the end with this project's own rules. Values that live in config files
(global.json, Directory.Build.props) are referenced, not restated, so this
file cannot go stale against them. -->

## Build & toolchain
- The SDK is pinned in `global.json` (`rollForward: latestFeature`) — that file is the source of truth for the version; do not restate it here.
- Central Package Management: reference packages as `<PackageReference Include="X" />` (no `Version`); add/update the version in `Directory.Packages.props`.
- `TreatWarningsAsErrors=true` for every project and configuration — nullable and analyzer warnings fail the build. Fix them or suppress explicitly via `NoWarn`, never leave them to rot.
- `Directory.Build.props` redirects build output into per-host-OS dirs: `bin/<linux|windows|osx>/`, `obj/<linux|windows|osx>/`, so WSL and Windows builds coexist. Look there for artifacts; there is no shared `obj/`.
- Published libraries multi-target `{{SUPPORTED_TFMS}}` (property `SupportedTargetFrameworks` in the root `Directory.Build.props`); non-shipped projects (`tests/`, `benchmarks/`, `examples/`) use the single host TFM `{{HOST_TFM}}` (`HostTargetFramework`). A project outside those areas declares its own `TargetFramework`.
- **Local build memory gate (Linux/WSL):** immediately before each command that can build (including `dotnet test` or `dotnet run` without `--no-build`), read `MemAvailable` from `/proc/meminfo`. Start only if it is at least 2.5 GiB (`2621440 kB`; adjust to the machine). Below that threshold, report the measured amount and suggest closing unused IDE/browser sessions, waiting for other builds to finish, or stopping unused containers. Recheck before retrying.
- If the repo has a BenchmarkDotNet app (`benchmarks/`), run it with `dotnet run --project <benchmark-project> -c Release -- --filter *<BenchmarkName>*`.

## C# semantic analysis (Roslyn-only)
- **Roslyn-only.** Definitions, references, call sites, implementations, overloads and renames go through the `roslyn` tool; text search reads only non-symbol material (string literals, comments, docs, configs).
- V2: the tool is never top-level — call it inside `execute`: `const r = await tools.roslyn({ action: "refs", target: "Ns.{{PROJECT_NAME}}.Type.Member" }); return r`. A missing catalog entry means the catalog is partial, not the tool gone: run `search({ query: "roslyn" })` first.
- Batch calls in ONE `execute` (`Promise.all([...])`): the `MSBuildWorkspace` cold start is slow and is paid once. Pass `solution: "<path-to>/{{SOLUTION_FILE}}"` only when auto-detection is wrong or the call is made from outside this repo.
- Actions: `structure`, `types`, `symbols`, `members`, `refs`, `callers`, `implementations`, `rename`; pass symbols by full name.
- Bulk renames: `rename <symbol> <newName>` (dry-run), then `apply=true` once the diff looks right — never file-by-file edits. Verify with `dotnet build`.

### Searching text (ignore-aware only)
- Plain text is searched with ignore-aware tools only: the built-in `grep` (ripgrep), `rg`, or — cheapest — `git grep` (tracked files only), scoped to sources: `rg -n --glob '*.cs' '<literal>' src tests` or `git grep -n '<literal>' -- 'src/**' 'tests/**'`.
- Shell `grep -r` / `grep -rn` / `grep -R` / `find` over the tree is the thing to avoid: they ignore `.gitignore` and walk `bin/`, `obj/` and `TestResults/` — on a built worktree that is ~1 GB of artifacts to find a few MB of sources. Search hygiene, not style.

## .NET skills routing

The host ships a large on-demand .NET skills pack. Never load the whole pack: match the task signal below and load only the named skills for the step. This table is canonical; project overlays (e.g. `.opencode/skills/dotnet-pdca-overlay/`) point here instead of copying it. A registered skill loads with the `skill` tool; otherwise read it directly from the pack: `~/.config/opencode/skills-deepseek/<name>/SKILL.md` (host-specific path — adjust). When the signal is unclear, load `dotnet-advisor` (the pack's router) and let it route.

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
- Source folders: aim for 5–7 source files directly per folder, with a hard maximum of 10 — in `src/**` and `tests/**` alike. Split larger folders into cohesive subfolders by responsibility; folders with fewer than 5 files are fine. A move only changes the folder: namespaces and the public API stay unchanged.
- Async naming: use the `Async` suffix only when a method has a synchronous twin. A lone async method keeps the plain name.
- Public API changes are extend-only (no removed/changed members, no new required parameters); the full design base lives in `.opencode/skills/dotnet-pdca-overlay/SKILL.md` §Дизайн-база — load it before changing public API.
- Line endings: CRLF throughout (see `.gitattributes`). Preserve CRLF when writing/editing; never leave LF-only or mixed files. Normalize after edits: `perl -pi -e 's/\r?\n/\r\n/g' <file>`.

## Tests
- Run unit tests with `dotnet test tests/<project> -c Debug`; focus one test with `--filter "FullyQualifiedName~<TestName>"`. With xUnit v3 native filters also work: `dotnet run --project tests/<project> -c Debug -- -class <Namespace.ClassName>` (`-method`, `-namespace`, `-trait`).
- A test that needs a live dependency (database, container, service) is an integration test and exercises that real dependency; a test that needs none is a unit test and belongs in the matching unit project. Keep the two kinds in separate projects so skips and fixtures stay honest.
- Changes that affect external-system behaviour (SQL generation, providers, protocols) require live evidence from the affected integration group — follow `.opencode/skills/running-integration-tests/SKILL.md` for selection, serialization, and result reconciliation. Delete that skill (and this bullet) if the project has no live tests.
- Assertion style is project policy: fix it in "Project specifics" below (library, allowed `Assert.*` exceptions) and enforce it there, not by convention drift.

## Git
- Create Git worktrees only in persistent directories that survive restarts. Never use temporary storage such as `/tmp` (including `/tmp/opencode`) for a worktree.
- The user pushes; `git push` stays with them.
- No commits unless explicitly asked — including in separate git worktrees.
- No merges and no merge commits unless explicitly asked: `git merge` inherently requires commits, so patch is the default integration mechanism. (Exception: a cycle explicitly started with auto-commit permission may commit/merge inside its own worktree.)
- Worktrees integrate by **patch, not commits**: in each worktree produce a diff (`git diff <base> > /tmp/<name>.patch`, or `git diff` for uncommitted changes), apply it into the target tree (`git apply` / `patch`), and leave the result uncommitted for the user to review.

## Docs
- Generated documentation output (`docs/api/`, `docs/_site/`) is gitignored and rebuilt by CI/user — agents verify documentation by reading and searching `docs/**` and by checking links, anchors and `toc.yml` text; broken xrefs surface in CI. Do not run heavy doc-generation tools on your own initiative unless this project's "Project specifics" says otherwise.
- Renaming a public type or method requires updating all documentation trees (prose, samples, source paths, curated API reference) in the same change. Search every docs tree for the old name first (`rg -n "<old-name>" docs`, or `git grep`).
- Moving a guide page into a separate section (or deleting one) leaves a gap in a numbered page series: renumber the remaining pages consecutively and update every link and `toc.yml` entry in the same change — never leave a hole.
- Internal specs are not public documentation: no links from published pages to internal spec directories. Keep the reasoning inline or point to a public page.

## Brainstorming & tracking
- Load `.opencode/skills/project-brainstorming/SKILL.md` together with the global `brainstorming` skill before starting a brainstorm; this project's overlay adds the prior-decision check and this project's tracking policy. Delete this section if the project does not use that skill.
- The overlay only adds tracking; brainstorming's approval gates stay unchanged, and no git commit/push/merge is granted by it.

## Project specifics

<!-- Fill in: project layout map (where the engine, adapters, tests and
tools live, with file:line anchors), domain invariants an agent must not
break, test-project roles, coverage/mutation gates if any (thresholds,
commands, when they are required), assertion style, tracker/milestone
rules, and any local environment routes (connection variables, container
runtimes). Project rules here override the generic sections above. -->
- TODO(project): layout, invariants, test roles, gates, assertion style.
