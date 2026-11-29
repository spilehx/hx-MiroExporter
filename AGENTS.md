# AI guidance

Detailed project guidance is under `.ai/`. Read only the documents relevant to the current task.

- [Code style](.ai/CODE_STYLE.md): apply when writing, modifying, or reviewing code, configuration, scripts, or embedded web content. Follow its precedence rules.
- [Ways of working](.ai/WAYS_OF_WORKING.md): apply to implementation scope, permissions, validation, and completion reporting.
- [Architecture](.ai/ARCHITECTURE.md): consult when a task affects component responsibilities, data flow, persistence, dependencies, packaging, installation, or runtime boundaries.

Implementation is evidence of current behaviour, not authority to override approved functional requirements, architectural decisions, working practices, or coding standards. Resolve discrepancies using the applicable precedence rules and ask the developer about unresolved conflicts.

## Clarification

- Do not make significant assumptions. Ask one pertinent question at a time when ambiguity materially affects requirements, scope, behaviour, or correctness, and preserve confirmed decisions.
- Resolve routine implementation choices from established project conventions. Do not request clarification for conflicts already resolved by explicit precedence rules.

## Review scope and supporting context

Restrict findings to the requested review scope. Read relevant supporting implementation and AI guidance as needed to understand that scope, subject to task confirmation and repository-access restrictions. Supporting reads do not expand the scope of findings.

## Review tasks

- Follow [the pre-commit review task](.ai/tasks/PRE_COMMIT_REVIEW.md) when the user explicitly requests a pre-commit review or check. The request authorises its read-only static inspection without further confirmation.
- Follow [the refactor review task](.ai/tasks/REFACTOR_REVIEW.md) only for its documented trigger and preserve its separate yes/no confirmation before inspection.

The task documents own their invocation, scope, checks, limitations, and reporting procedures; do not duplicate or broaden them here.
