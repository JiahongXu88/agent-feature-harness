# Usage

Feature Harness should be invoked before bounded feature work. It is designed to make the agent read project memory, choose a feature, verify scope, implement, test, and update handoff records.

## Basic Usage

```text
Use feature-harness. Continue the next planned feature.
```

The agent should inspect the project harness files before coding:

```text
AGENTS.md
agent-harness/feature_list.json
agent-harness/progress.md
agent-harness/known_failures.md
agent-harness/decision_log.md
```

## Single Feature Mode Example

```text
Use feature-harness. Implement F001.
```

Use this when one feature has a clear ID, acceptance criteria, and verification path.

## Batch Feature Mode Example

```text
Use feature-harness. Implement the next three planned features with checkpoints after each feature.
```

Batch mode should still verify and update project memory after each completed feature.

## Recovery Mode Example

```text
Use feature-harness in recovery mode. The previous task was interrupted.
```

Recovery mode should inspect existing changes, progress records, known failures, and decision history before continuing work.

## Initialize Missing Harness Example

```text
Use feature-harness. Initialize missing harness files for this project, then stop before coding.
```

Use this when the required harness files are missing. The agent should create minimal placeholders and avoid inventing a full project plan unless explicitly requested.

## Mismatch / Stale Harness Example

```text
Use feature-harness. Continue the next planned feature, but first verify the harness matches the current project and branch.
```

If the harness appears stale, mismatched, or unrelated to the current repository, the agent should block feature work and ask for corrected context.

## Commit Rule Example

```text
Use feature-harness. Implement F001. You may create a local commit only after verification passes.
```

The skill should not push automatically. Commits should happen only when explicitly allowed and after verification passes.

## Recommended Prompts

```text
Use feature-harness. Implement F001.
```

```text
Use feature-harness. Continue the next planned feature.
```

```text
Use feature-harness in recovery mode. The previous task was interrupted.
```

```text
Use feature-harness. Initialize missing harness files, then stop before implementation.
```

```text
Use feature-harness. Implement the next feature and update progress.md, known_failures.md, and decision_log.md after verification.
```
