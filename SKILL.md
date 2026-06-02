---
name: feature-harness
description: Use before implementing a new feature in any project, before explicitly authorized batch feature work, or when recovering interrupted or partial feature work. Check Harness Engineering project memory files, require Codex to read them before coding, verify the harness matches the current project, branch, and task context, and block feature work if required files are missing, empty, placeholders, stale, mismatched, unrelated, or insufficient to choose and verify a feature. Use when the user asks to implement a new feature, start a new module, continue the next feature from feature_list.json, continue an interrupted feature task, or explicitly says to use feature-harness. Do not use for read-only analysis, small bug fixes, diff review, verification-only tasks, explanation-only tasks, or documentation-only changes unless the docs are part of a new feature or the user explicitly asks for this skill.
---

# Feature Harness

Use this workflow to keep feature development bounded, context-aware, and verifiable.

## Required Files

Before coding, identify the project root. Prefer `git rev-parse --show-toplevel`; if unavailable, use the current working directory.

Required harness files:

- `AGENTS.md`
- `agent-harness/feature_list.json`
- `agent-harness/progress.md`
- `agent-harness/known_failures.md`
- `agent-harness/decision_log.md`

Optional but recommended context:

- `agent-harness/demo_script.md`
- `docs/product/mvp-scope.md`
- `docs/architecture/overview.md`

## Step 1: Check Harness Structure

Check whether every required file exists under the project root.

If any required file is missing:

1. Create the missing parent directories and minimal placeholder files.
2. Make the placeholder status obvious with `TODO` text.
3. Stop before coding.

Use minimal placeholders only. Do not invent a full product plan unless the user explicitly asks.

## Step 2: Block Incomplete Harnesses

Treat a required file as incomplete if it is missing, empty, obviously a placeholder, unrelated to the current project, or lacks enough information to choose and verify a feature.

If any required file is incomplete, stop before coding and output:

```text
Feature work is blocked because the project Harness is incomplete.
```

Then list:

- Missing files
- Empty or placeholder files
- What should be filled before coding

Do not implement the feature until the required Harness files are filled.

## Harness Context Guard

Before using existing harness files for a new feature task, verify that the harness belongs to the current project, current branch, and current task context.

This check is required because old harness files may remain in the same local directory after branch switching, task switching, or local-only Codex workflows.

### Step A: Check Current Git Context

Before coding, check:

1. Current working directory.
2. Current Git branch, if this is a Git repository.
3. `git status --short`, if this is a Git repository.
4. Whether `AGENTS.md` exists.
5. Whether `agent-harness/feature_list.json` exists.
6. Whether `agent-harness/progress.md` exists.
7. Whether `agent-harness/decision_log.md` exists.

If the project is not a Git repository, continue only if the user explicitly says this is expected.

### Step B: Check Harness Identity

Read the top-level metadata in `agent-harness/feature_list.json` if present.

Recommended metadata format:

```json
{
  "project": "<project name>",
  "goal": "<project goal>",
  "branch": "<expected branch or empty>",
  "features": []
}
```

If the file is an array-only feature list, treat it as legacy format and infer project identity from:

1. `AGENTS.md`
2. `progress.md`
3. `decision_log.md`
4. Feature titles in `feature_list.json`

Do not rewrite the file solely to add metadata unless the user asks.

### Step C: Detect Stale Or Mismatched Harness

Treat the harness as suspicious if any of the following is true:

1. `AGENTS.md` describes a different project than the current user task.
2. `feature_list.json` contains features unrelated to the current task or repository.
3. `progress.md` recent entries refer to a different project, old branch, old task, or unrelated goal.
4. `decision_log.md` architecture decisions clearly do not apply to the current project.
5. `feature_list.json` metadata branch conflicts with the current Git branch.
6. The user asks to start a new unrelated task, but the existing harness still describes an old task.
7. The current directory name, package name, or repository content conflicts with the harness project name.
8. The harness contains placeholders from a previous initialization and has not been filled for the current project.

### Step D: Block Feature Work On Mismatch

If the harness looks stale or mismatched, do not implement the feature.

Output:

```text
Harness context mismatch detected.

Current context:
- Working directory:
- Git branch:
- User requested task:
- Detected harness project:
- Detected harness goal:
- Latest progress entry:

Mismatched files:
- ...

Recommended action:
- Use a separate git worktree or separate directory for this new task; or
- Archive the old harness and initialize a new one; or
- Confirm explicitly that the existing harness should be reused.
```

Do not continue until the user confirms what to do.

### Step E: Safe Reuse Rule

Only reuse existing harness files if:

1. The project goal matches the user's current task.
2. The feature list contains a relevant next feature.
3. Recent progress entries are consistent with the current task.
4. Known failures and decisions apply to the current repository.
5. The user has not indicated this is a separate new task.

If all checks pass, continue normally.

### Step F: New Task In Same Directory

If the user says this is a new unrelated task in the same local directory, do not silently reuse the old harness.

Suggest one of these options:

1. Create a new git worktree for the new task.
2. Archive old harness files under `.harness-archive/<timestamp>/`.
3. Reinitialize `agent-harness/` for the new task.
4. Ask the user which option they prefer.

Do not automatically delete old harness files. Do not automatically overwrite old harness files.

### Step G: Branch Switching Rule

If the Git branch changed since the last progress entry or since the branch recorded in `feature_list.json`, stop and ask whether the harness should be reused.

If the user confirms reuse, record the branch switch in `progress.md`.

If the user does not confirm, do not continue.

### Step H: Output Requirement

At the start of any feature task using this skill, output a short Harness Context Check:

```text
Harness Context Check:
- Working directory:
- Git branch:
- Detected harness project:
- Detected harness goal:
- Harness status: valid / incomplete / suspicious / mismatched
- Decision: continue / block / ask user
```

Only continue coding if Harness status is valid.

## Step 3: Read Project Memory

If all required files exist and are complete enough, read them before coding:

- `AGENTS.md`
- `agent-harness/feature_list.json`
- `agent-harness/progress.md`
- `agent-harness/known_failures.md`
- `agent-harness/decision_log.md`

Read optional recommended files when they exist and appear relevant.

Before coding, summarize in 5 to 8 lines:

- Current project goal
- Current feature to implement
- Known scope traps
- Relevant architecture decisions
- Expected verification command

## Execution Modes

Choose one execution mode before coding.

### Single Feature Mode

Use Single Feature Mode by default.

Use it for core features, architecture changes, security-related work, filesystem, command execution, permissions, sandbox behavior, broad changes, high-verification-cost features, and any task where batch work is not clearly safe.

Rules:

- Select exactly one feature.
- Implement only that feature.
- Run the selected feature's verification.
- Update `agent-harness/feature_list.json`.
- Append `agent-harness/progress.md`.
- If the user explicitly allowed commit and verification passed, commit after the checkpoint.
- Do not continue to another feature unless the user explicitly asks.

### Batch Feature Mode

Use Batch Feature Mode only when the user explicitly allows continuous feature work, such as "batch mode", "complete several small features", "continue after each feature", or "this round may do F001-F003".

Use it only for small, closely related features with concentrated changes, shared or lightweight verification, and low rollback risk.

Do not use Batch Feature Mode for core architecture, security boundaries, filesystem isolation, command execution, approval flow, broad refactors, or new dependency introduction.

Rules:

- Still implement only one feature at a time.
- After each feature, checkpoint before considering the next feature.
- For each completed feature, run verification, update `feature_list.json`, append `progress.md`, record risks, and suggest a commit message.
- If the user explicitly allowed commit and verification passed, commit each completed feature separately.
- Do not record multiple features only after the whole batch.
- Do not skip verification before entering the next feature.

Before continuing to another feature, stop batch mode if:

- Current context is long or task history is complex.
- Current verification is incomplete.
- Current feature has unresolved risk.
- The next feature is not small.
- The next feature touches a different module.
- A new dependency or architecture decision is needed.
- A network error, tool interruption, or workspace anomaly occurred.
- `progress.md` or `feature_list.json` was not successfully updated.

When stopping batch mode, output:

```text
Batch checkpoint reached.
Last completed feature:
Next suggested feature:
Reason to stop:
Start a new task to continue.
```

### Recovery Mode

Use Recovery Mode when a task was interrupted, context is insufficient, tools or network failed, the workspace has uncommitted partial work, `feature_list.json` has `in_progress` or `partial`, `progress.md` shows an unfinished latest entry, or the user says to continue a previous task.

Rules:

- Do not start a new feature first.
- Check `git status`.
- Read `feature_list.json`, `progress.md`, `known_failures.md`, and `decision_log.md`.
- Identify the last confirmed completed feature.
- Identify the current in-progress or partial feature.
- Check which feature `git diff` appears to belong to.
- Prefer finishing the partial feature if it is coherent.
- If the partial work is clearly unusable, recommend revert but do not revert unless the user explicitly allows it.
- Do not assume an interrupted feature is complete unless verification passed and both `progress.md` and `feature_list.json` were updated.

Output:

```text
Recovery Check:
- Last completed feature:
- Current in-progress or partial feature:
- Uncommitted files:
- Verification status:
- Recommended action: continue current feature / verify and mark done / revert partial changes / ask user
```

## Feature Status

Support these recommended `feature_list.json` statuses:

- `todo`: not started
- `in_progress`: currently being implemented
- `implemented`: code exists but verification is incomplete
- `verified`: verification passed but final confirmation is not complete
- `done`: verification passed and project memory was updated
- `blocked`: blocked by an unresolved issue
- `partial`: interrupted or half-finished
- `deferred`: intentionally postponed

Stay compatible with projects that only use `todo`, `in_progress`, and `done`. Do not force schema migration.

## Step 4: Select Feature And Mode

Identify the execution mode and selected feature before editing code.

- If the user specified a feature ID, select that feature.
- If the user did not specify a feature ID, choose the highest-priority todo feature from `feature_list.json` and state it clearly.
- If no clear feature is available, stop and ask the user to choose or add a feature.
- If Recovery Mode is triggered, resolve the recovery check before selecting a new feature.

Feature boundary rules:

- In Single Feature Mode, implement only one feature and stop after checkpoint.
- In Batch Feature Mode, still implement one feature at a time and checkpoint before continuing.
- Do not implement adjacent features inside the same checkpoint.
- Do not expand MVP scope.
- Do not introduce dependencies unless necessary for the selected feature.
- Do not push unless the user explicitly asks.

## Step 5: Implement Within The Boundary

During implementation:

- Modify only files needed for the selected feature.
- Avoid broad refactors and unrelated infrastructure.
- Follow `AGENTS.md`.
- Avoid traps listed in `known_failures.md`.
- Respect decisions listed in `decision_log.md`.

## Step 6: Verify

Run the verification commands listed for the selected feature in `feature_list.json`.

If verification cannot be run, explain why clearly. Do not mark the feature as done unless verification passed or the limitation is explicitly recorded in project memory.

## Step 7: Update Project Memory

After implementation:

- Update `agent-harness/feature_list.json`.
- Append a dated note to `agent-harness/progress.md`.
- Update `agent-harness/known_failures.md` if a repeated trap was found.
- Update `agent-harness/decision_log.md` if an architecture decision was made.

## Checkpoint Rule

Checkpoint after every completed feature in Single Feature Mode and Batch Feature Mode.

Each checkpoint must include:

1. Verification result.
2. `feature_list.json` status update.
3. `progress.md` appended record.
4. Risks / not verified record.
5. Suggested commit message.
6. Commit only if the user explicitly allowed commit and verification passed.

Without a checkpoint, do not enter the next feature.

## Commit / Push Rule

- Do not push unless the user explicitly asks.
- Do not commit by default.
- Commit only if the user explicitly allowed commit for this task, the selected or checkpointed feature is complete, verification passed, no blocking issue remains, and project memory was updated.
- In Batch Feature Mode, commit after each completed feature when commit is allowed, not after the whole batch.
- If commit is not allowed, only suggest a commit message.

## Context Limit Rule

Before starting another feature in Batch Feature Mode, decide whether the current context is still safe.

If context is long, task history is complex, or the next feature is not trivial, stop and recommend starting a new task. Do not keep working until the context window is exhausted.

## Final Output

End with:

- Execution mode: single-feature / batch / recovery
- Harness check result
- Selected feature
- Checkpoint status
- Last completed feature
- Current partial feature, if any
- Files changed
- Commands run
- Verification result
- Risks / not verified
- Project memory updates
- Whether it is safe to continue in the same task
- Next recommended task
