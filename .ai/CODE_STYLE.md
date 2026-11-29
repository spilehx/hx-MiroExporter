# Code style

Apply these rules to Haxe, POSIX shell, build/configuration files, and embedded HTML, CSS, and JavaScript where their syntax permits.

## Rule precedence

- Preserve correctness and external contracts, including CLI commands, HTTP routes, JSON fields, archive conventions, resource names, filesystem layouts, macro defines, native/tool interfaces, and generated-output formats.
- Existing compiler, formatter, and linter configuration takes precedence. The repository currently has no dedicated formatter or linter configuration; do not introduce or reconfigure tools without approval.
- Explicit language-specific rules override general rules. Otherwise, requirements override local style; preferences (`prefer`) yield to established local conventions.
- Do not reformat, reorder, or refactor unrelated code.

## General conventions

- Use descriptive, domain-specific names. Retain established acronyms such as RTB, HTTP, JSON, and URL.
- Give each module, class, and function one clear responsibility. Reuse cohesive existing utilities before adding equivalents; avoid speculative layers and excessive helpers.
- Prefer immutable values and narrow scopes. Declare explicit types at public or boundary-facing APIs and where inference obscures intent.
- Use straightforward control flow and early returns for invalid, empty, or completed cases. Distinguish null, absence, zero, and empty values when their meanings differ.
- Extract repeated or semantically meaningful values into named constants. Do not abstract one-off literals when doing so would obscure the code.
- Validate external inputs at archive, JSON, HTTP, filesystem, URL, command, and macro boundaries. Do not add redundant checks for guarantees already established by types or validated invariants.
- Preserve errors or return explicit failures with useful operation and object context. Do not silently swallow failures unless the operation is deliberately best-effort and nearby code establishes that behaviour.
- Use the existing logging macros for application diagnostics. Avoid duplicate lifecycle and polling output.
- Keep comments brief and focused on non-obvious intent, constraints, or contracts. Do not restate code.
- Remove imports or dependencies made unused by the scoped change. Preserve existing import order unless the affected file establishes a clear ordering convention.

## Formatting

- Use K&R brace placement and explicit braces for control-flow bodies where the language supports them.
- Use spaces around binary operators and after commas, with no padding immediately inside parentheses or brackets.
- Wrap for readability without imposing a new fixed line limit. Separate logical blocks with blank lines.
- Preserve the indentation convention of an existing file. Use four spaces for new Haxe files and new standalone Haxe blocks; do not reindent legacy tab-indented files as an unrelated change.

## Haxe (`.hx`)

### Names, types, and declarations

- Use `PascalCase` for types and `camelCase` for functions, variables, and fields. Use `UPPER_SNAKE_CASE` for constants. Preserve required accessor names such as `get_value`.
- Write annotations as `value:String` and function types as `String -> Void`.
- Prefer concrete types, typedefs, interfaces, or type parameters over `Dynamic`. `Dynamic` is appropriate at genuinely dynamic JSON or reflection boundaries; validate before relying on fields or values.
- Put `package` first, followed by targeted imports. Do not add wildcard imports. Keep macro-only imports inside `#if macro` guards.
- Prefer `final` for immutable bindings when supported by the configured Haxe version and consistent with the affected code.
- Specify property access deliberately, such as `(get, null)` or `(default, null)`, when exposing state.
- Prefer double-quoted Haxe strings. Generated markup may use single-quoted Haxe strings when that reduces escaping and matches the existing renderers.
- Declare `Void` return types on public and boundary-facing functions; add other explicit return types where they clarify contracts. Follow nearby declarations for private functions unless changing their contract.
- Follow nearby metadata, macro, callback, and arrow-function conventions. Add `inline` only for a concrete project need.

### Boundaries and resources

- Close file, socket, and other native resources on successful and failure paths. Pair every mutex acquisition with a release on every reachable path.
- Preserve path-containment validation before reading or deleting paths derived from requests or archives. Normalize paths consistently with the established helpers.
- Escape dynamic values for their destination context. HTML escaping is not interchangeable with URL encoding, JSON encoding, or shell quoting.
- Preserve large numeric identifiers as strings where the existing raw-data readers do so to avoid precision loss.
- Macro code must report compile-time failures through `Context.error` with useful source context and retain conditional macro imports.

## Embedded HTML, CSS, and JavaScript

These languages are generated inside Haxe strings in the offline renderer, index route, and session script builder.

- Keep generated markup valid, escaped, and readable in its rendered form. Preserve string-concatenation indentation established by the containing Haxe file.
- Use semantic HTML and retain accessibility attributes and labels when changing interactive elements.
- Use existing CSS class and JavaScript identifier conventions. Avoid global browser state when a local scope is practical.
- Validate browser input on the server as well as in JavaScript. Client-side extension or URL checks are usability measures, not trust boundaries.
- Check HTTP response status and handle expected failures. Keep heartbeat/disconnect failures best-effort only where the existing session design requires it.
- Do not introduce a separate frontend toolchain without approval.

## POSIX shell (`tools/install.sh`)

The installer declares `#!/bin/sh`; write portable POSIX shell, not Bash-specific syntax.

- Use `snake_case` for functions and local-style variables, matching the script. Preserve externally meaningful uppercase state variables and colour constants.
- Declare functions as `name() {`. Do not use `function`, arrays, `[[ ... ]]`, process substitution, or other Bash-only features.
- Use `[ ... ]` with required spacing and explicit string or numeric operators.
- Omit spaces around assignments. Double-quote expansions, substitutions, and paths unless splitting is intentional and documented. Use `$(...)`, not backticks.
- Use braces where needed to disambiguate parameter expansion. Preserve deliberate field splitting used for semantic-version components.
- The script currently uses `set -e`; do not add `pipefail` or `set -u`, and do not rely on `set -e` where a failure requires cleanup, fallback, or a specific message. Check such statuses explicitly.
- Preserve the cleanup trap for temporary files. Validate paths before destructive commands and keep temporary work under `mktemp -d`.
- Direct errors to standard error when changing output behaviour. Use `printf` for prompts and exact formatting; ordinary informational output may retain the existing helpers.

## Build and configuration

### HXML

- Preserve one compiler option or command directive per logical line and the existing multi-stage `--next` structure.
- Keep source paths, libraries, main class, target output, and post-build binary movement synchronized with release automation.
- Do not add dependencies or compiler defines without accounting for local and release installation requirements.

### GitHub Actions YAML

- Preserve valid YAML indentation and pin explicit tool or action versions consistently with the existing workflow.
- Keep release permissions no broader than required. Treat workflow inputs and interpolated shell values as external input.
- Coordinate dependency, output-path, version-define, and artifact-name changes with `build.hxml` and installer expectations.
