# Ways of working

See [code style](CODE_STYLE.md) for implementation conventions and [architecture](ARCHITECTURE.md) for component boundaries and data flow.

## Static changes by default

A file-change request authorises inspection and scoped file edits only. It does not authorise builds, compilation, application or installer execution, tests, containers, servers, browser launches, network calls, runtime verification, release creation, deployment, commits, or pushes. Perform any such action only when the developer explicitly requests it.

When runtime validation is not authorised, use proportionate static checks and report what was and was not verified. Do not imply that compilation or behaviour was tested. The repository currently contains no automated test suite; do not invent a testing policy.

## Developer-led design

The developer owns requirements, architecture, and structure. Implement requested changes within the existing design. Do not add frameworks, frontend toolchains, layers, helper systems, dependencies, abstractions, or new patterns unless requested or clearly required by the approved change.

Ask one question at a time when ambiguity materially affects scope, behaviour, compatibility, destructive effects, or correctness. Follow established code and approved guidance for routine choices. Preserve confirmed decisions throughout the task.

## Focused changes

- Make the smallest clean change that satisfies the request.
- Preserve unrelated work, including staged, unstaged, and untracked files. Never discard or overwrite changes merely to obtain a clean worktree.
- Avoid unrelated refactors, broad formatting, opportunistic cleanup, and complexity for hypothetical requirements.
- Inspect the affected entry point, callers, consumers, and relevant configuration before changing a contract.
- Reuse existing paths, exporters, renderers, request wrappers, repository helpers, and dependencies before creating equivalents.
- Keep user-facing commands, README instructions, generated formats, and AI guidance synchronized when the approved change affects them.

## Project boundaries

- Treat `.rtb` archives, ZIP entries, uploaded JSON/base64, filenames, URLs, HTTP parameters, persisted manifests, environment variables, and workflow inputs as untrusted input.
- Changes to output path derivation, recursive deletion, export replacement, installation paths, `sudo` commands, shell command construction, or release publishing require explicit attention to their destructive or external effects. Do not execute them without separate permission.
- HTML, CSS, and JavaScript generated inside Haxe are source code, not generated files. Review both the Haxe escaping and the resulting browser context when changing them.
- Export directories and manifest/HTML files produced at runtime are generated outputs. Change their source producers and all consumers rather than editing generated instances.
- If a dependency changes, coordinate `build.hxml`, `.github/workflows/release.yml`, source imports, and documentation as applicable. Do not install dependencies without permission.
- Account for the repository-local `src/hx_webserver` classes as well as the external `hx_webserver` library when changing that package boundary.

## Documentation and completion

Update existing documentation only when the requested behaviour or developer workflow changes; do not create speculative documentation. Keep detailed architecture and coding rules in their owning documents and cross-reference them instead of duplicating them.

On completion, report concisely:

- the files and behaviour changed;
- material decisions or assumptions;
- static checks performed; and
- builds, tests, runtime behaviour, or platform paths that remain unverified.

Do not commit, push, publish a release, or deploy unless the developer explicitly requests that separate action.
