---
name: running-integration-tests
description: Run {{PROJECT_NAME}}'s live integration tests against real dependencies (existing local database/service instances, an in-process file database, or containers only on explicit request). Use for provider/service selection, connection troubleshooting, serial execution, and native test-ID reconciliation.
---

# Run {{PROJECT_NAME}} integration tests

<!-- Template skeleton (from the nextorm skill, generalized). After adoption:
replace every {{PLACEHOLDER}}, delete sections that do not apply, and delete
this skill entirely if the project has no tests needing a live dependency. -->

## Choose the runtime

- **Existing local instances are the default route for server dependencies.** Connect to the already-running test endpoints; the test run does not own those instances and must not restart or reconfigure them.
- **In-process/file dependencies** (e.g. a file-based SQLite connection) run inside the test process and need no container — only where the fixture genuinely uses them as the real dependency.
- **Containers (Testcontainers/Podman/Docker): only when explicitly requested.** Keep any failure of the default route visible; do not switch runtimes automatically. A skipped group is not evidence the group passed.
- **CI is unchanged.** Use bounded affected groups for local regression checks; a separately declared integration/release gate stays complete and runs only through its owning acceptance process.

## Run serially

1. **Build the affected test project once.** Freeze the test assembly and discovery configuration, then reuse that build for each group (`--no-build` when using `dotnet run`).
2. **Select affected paths from the fixtures.** Inspect fixture and test usage (including per-row theory parameters) before choosing a class/method filter, and verify the discovered roster matches the intended group. Keep mixed/unresolved cases visible; do not edit tests merely to make a filter work.
3. **Serialize runs that share state.** Hold a lock file (e.g. `{{LOCK_FILE}}`, default `/tmp/opencode/integration/run.lock`) throughout a run that reuses instances or seed data, and check for competing test hosts before starting.
4. **Bound the run.** Apply a timeout to the selected group.
5. **Record the run.** Keep candidate and test-assembly identities, selected scope, command, exit code, log, and endpoint ownership together. A git identity alone does not prove which prebuilt binary ran. Keep connection values and credentials out of the record.

Completion criterion: every selected case has exactly one recorded terminal outcome, and cleanup claims match verified ownership.

## Connect to existing instances

1. Read the selected fixture (`{{FIXTURE_PATH}}`) for the required dependency version, initialization, and connection options. Confirm the selected tests accept an external endpoint.
2. Verify the endpoint's identity, readiness, and version with an authenticated query from the test process's own network namespace. An unavailable or mismatched endpoint blocks that group — report which instance/route/prerequisite failed and run the other groups independently.
3. Pass the connection through the fixture's variable: `{{CONNECTION_ENV_PREFIX}}_<DEPENDENCY>_CONNECTION` (one variable per dependency). If a test ignores the override or would use another runtime, leave that case outstanding.
4. Run the selected test IDs from the frozen build; a class selector is sufficient only when discovery confirms it selects exactly the affected group.

## Reconcile by native test ID

- Save the expected roster and the native test events for each group. Match case IDs and, for cases that expand at execution, account for every expected result ID. Every expected result must have exactly one terminal outcome: passed, failed, or skipped. Report missing, unexpected, duplicated, failed, and not-run results separately — a missing result is not a skip.
- Require all selected cases to finish with no failures before claiming the group passed. Compare skip reasons with a project skip budget (`{{SKIP_BUDGET_FILE}}`) only when the declared scope includes canonical full-suite acceptance; an opt-out variable is not evidence for an affected dependency.
- Record build/configuration, fixture version, exact selected IDs, result receipt and logs, plus cleanup status. Keep evidence separate if the build changes unless reuse is justified by equivalent inputs.

## Keep full acceptance separate

This local workflow does not authorize a full-suite run. When an existing acceptance or release scope requires the canonical full suite, its owning process runs the complete integration and coverage gates with their existing commands and thresholds. Do not replace that gate with bounded local groups, and do not run it for a narrow scope that does not declare it.

## Containers only on explicit request

When the project routes container runs through a wrapper, invoke it as documented there (`{{WRAPPER_COMMAND}}`); otherwise run the selected group directly with the connection variable set. Leave pre-existing instances running and record their ownership as external; remove only disposable infrastructure owned by this run, and claim cleanup only if verified.
