# Agent Feature Harness

An instruction-only agent skill for bounded, context-aware, and verifiable feature development.

一个用于约束 AI Agent 功能开发流程的纯指令型 Skill：先读取项目记忆，再选择明确 feature，验证通过后再进入下一步。

## Overview

Feature Harness is a generic skill for AI coding agents and agent systems. It gives an agent a repeatable workflow for reading project memory, selecting a bounded feature, implementing only that feature, verifying the result, and updating handoff records.

It is compatible with Codex-style skill directories, but it is not a Codex-only project.

## What It Solves

- Context loss
- Stale project memory
- Scope creep
- Branch switching confusion
- Unfinished partial feature work
- Lack of verification
- Lack of project handoff records

## What It Does

- Checks `AGENTS.md`
- Checks `agent-harness/feature_list.json`
- Checks `agent-harness/progress.md`
- Checks `agent-harness/known_failures.md`
- Checks `agent-harness/decision_log.md`
- Supports single-feature mode
- Supports batch mode with checkpoints
- Supports recovery mode
- Blocks stale or mismatched harness context
- Updates project memory after work

## When To Use

- Implementing a new feature
- Starting a new module
- Continuing next planned feature
- Recovering interrupted feature work
- Explicitly requesting feature-harness

## When Not To Use

- Read-only analysis
- Small bug fixes
- Diff review
- Verification-only tasks
- Explanation-only tasks
- One-off throwaway experiments

## Installation

### Generic Installation

Copy `SKILL.md` into the skill or instruction directory used by your agent system. Name the skill folder `feature-harness` when your system supports folder-based skills.

### Codex User-Level Installation

Windows:

```text
%USERPROFILE%\.codex\skills\feature-harness\SKILL.md
```

macOS / Linux:

```text
~/.codex/skills/feature-harness/SKILL.md
```

### Codex Project-Level Installation

```text
<project>/.codex/skills/feature-harness/SKILL.md
```

### Other Agent Systems

Use the equivalent local skill, instruction, or policy directory for your agent system. This repository is instruction-only and does not require scripts or dependencies.

中文说明：如果你的 Agent 支持加载本地 Skill，只需要把 `SKILL.md` 放到对应的 Skill 目录。

See [docs/installation.md](docs/installation.md) for details.

## Usage Examples

```text
Use feature-harness. Implement F001.
```

```text
Use feature-harness. Continue the next planned feature.
```

```text
Use feature-harness in recovery mode. The previous task was interrupted.
```

See [docs/usage.md](docs/usage.md) for more examples.

## Recommended Project Harness Structure

```text
AGENTS.md
agent-harness/
  feature_list.json
  progress.md
  known_failures.md
  decision_log.md
```

An example starter harness is available in [examples/minimal-harness](examples/minimal-harness).

## Safety

- Instruction-only
- No scripts
- No automatic push
- No automatic deletion
- Commit only when explicitly allowed and verification passed
- No secrets in harness files

中文说明：这个 Skill 只提供流程约束，不执行安装脚本，也不会自动推送代码。

## Version

v1.0.0
