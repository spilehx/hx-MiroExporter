# Pre-commit review

## Invocation

- Run this task when the user explicitly requests a pre-commit review or check. That request authorises the read-only static review below without an additional confirmation or exact command phrase.
- Do not run this review automatically, while editing these instructions, or as part of another task.

## Review scope

- Review every uncommitted change: staged, unstaged, and untracked. No project-specific exclusions are established.
- Use Git status to identify changed, renamed, deleted, and untracked paths. Inspect staged and unstaged diffs separately where necessary.
- Inspect each untracked file's contents directly because standard diffs do not include them.
- Assess deleted and renamed files for broken callers, imports, paths, documentation, build inputs, dependencies, and generated-format consumers.
- Read relevant supporting implementation, configuration, documentation, and AI guidance needed to understand the changes. Supporting reads do not expand findings beyond the uncommitted changes and effects caused by them.
- Perform a read-only static review. Do not modify files, make corrections, build, compile, run tests, start containers or servers, execute the application or installer, make network calls, commit, push, release, or deploy.

## Checks

Apply [the code style guide](../CODE_STYLE.md), including its precedence rules, and consult [the architecture map](../ARCHITECTURE.md) for component and ownership constraints.

1. **Correctness and compatibility:** Check control flow, types, null/empty handling, error propagation, CLI and HTTP contracts, JSON/manifests, export paths, generated HTML, build configuration, installation paths, and release artifact coordination.
2. **Security and trust boundaries:** Inspect archive entries, uploads, base64 and JSON parsing, filenames, URL/query parameters, path normalization and containment, file serving, recursive deletion, command construction, HTML/URL/JavaScript escaping, workflow inputs, and privileged installation operations.
3. **Resources and concurrency:** Check files, sockets, threads, mutex acquisition/release, request completion, heartbeat/session state, and cleanup on success and failure paths.
4. **Efficiency and reliability:** Identify material unbounded reads, copies, recursion, request sizes, repeated traversal, blocking work, races, or failure modes introduced or exposed by the changes. Avoid speculative micro-optimisation findings.
5. **Maintainability:** Check clear responsibilities, descriptive naming, focused reuse, diagnostics, embedded browser-code readability, and unnecessary complexity. Recommend splitting or refactoring only when a concrete issue justifies it.
6. **Dependencies and packaging:** Check `build.hxml`, local `hx_webserver` overrides, haxelib requirements, compile-time resources/macros, the release workflow, binary naming, and installer/download expectations when affected.
7. **Obsolete code:** Identify unused, duplicated, superseded, or unreachable code introduced by the changes or made redundant by them.

## Verification limitations

- Static inspection cannot guarantee compilation, runtime correctness, archive compatibility, concurrency safety, platform behaviour, installation success, or absence of regressions.
- The inspected repository has no automated test suite or test configuration. Do not invent test coverage or claim execution-based verification.
- Identify affected functionality and material risks that cannot be resolved statically. Distinguish confirmed defects, potential risks, unverified behaviour, blockers, and optional suggestions.
- Report unavailable supporting inputs or dependency behaviour when they prevent a conclusion.

## Report

Report confirmed findings first, grouped by impact severity and ordered from highest to lowest. For each finding:

- state the severity and classification;
- provide the file path and line number where applicable;
- explain the concrete impact and evidence; and
- recommend a specific correction.

Classify severity by impact, not correction effort:

- **Critical:** severe security, data loss, privilege, or system-integrity defect.
- **High:** significant correctness, security, stability, destructive-operation, or regression defect.
- **Medium:** material reliability, performance, compatibility, or maintainability defect.
- **Low:** minor code-quality, diagnostics, documentation, or style defect.

After confirmed findings, report material potential risks, unverified regression areas, and validation gaps separately. Label optional improvements as suggestions rather than defects.

If no confirmed issues are found, say so without claiming the change is regression-free. Do not make corrections; wait for further instructions.
