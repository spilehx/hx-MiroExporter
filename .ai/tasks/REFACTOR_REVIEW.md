# Refactor review

## Trigger and confirmation

- Run this task only when the user explicitly says `Do refactor review on [TARGET]`.
- `[TARGET]` must identify exactly one file or directory. If it is missing, nonexistent, or ambiguous, ask the user to clarify before confirmation or inspection.
- Before inspecting the target, ask: **"Run refactor review on [TARGET]? (yes/no)"**
- If the user responds `no`, stop without taking action.
- If the user responds `yes`, perform the review below.
- For any other response, request an explicit `yes` or `no`. Do not inspect the target before confirmation.
- Do not run this review automatically, while editing these instructions, or as part of another task.

## Review scope

- For a file target, review the complete file.
- For a directory target, review every file beneath it recursively, including untracked files within the target.
- Include existing code and staged or unstaged changes. Findings need not have been introduced by an uncommitted change.
- Apply only explicitly established exclusions; none are currently established for this repository.
- Read relevant callers, consumers, configuration, documentation, and AI guidance when needed to understand the target. Supporting reads do not expand the scope of findings beyond the target.
- Apply the **Checks** in [the pre-commit review task](PRE_COMMIT_REVIEW.md) to the full target. Do not import that task's invocation rules or its uncommitted-change-only scope.
- Perform a read-only static review. Do not modify files, make corrections, build, compile, run tests, start containers or servers, execute the application or installer, make network calls, commit, push, release, or deploy.

## Verification limitations

Apply the **Verification limitations** in [the pre-commit review task](PRE_COMMIT_REVIEW.md) to the target. Static inspection does not establish compilation or runtime correctness.

## Report

Follow the **Report** requirements in [the pre-commit review task](PRE_COMMIT_REVIEW.md). Report only actionable findings and material unverified risks relevant to the target, then wait for further instructions without making corrections.
