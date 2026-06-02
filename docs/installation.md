# Installation

Feature Harness is a generic instruction-only skill. Install it by copying `SKILL.md` into the skill or instruction directory used by your agent system.

中文说明：本仓库是通用 Skill 仓库，不绑定某一个具体 Agent。

## Generic Installation

1. Clone or download this repository.
2. Locate `SKILL.md`.
3. Copy it into your agent system's local skill directory.
4. Use `feature-harness` as the skill folder name when your system supports folder-based skills.

## Codex User-Level Installation On Windows

Install the skill at:

```text
%USERPROFILE%\.codex\skills\feature-harness\SKILL.md
```

## Codex User-Level Installation On macOS / Linux

Install the skill at:

```text
~/.codex/skills/feature-harness/SKILL.md
```

## Codex Project-Level Installation

Install the skill inside a specific project at:

```text
<project>/.codex/skills/feature-harness/SKILL.md
```

Project-level installation is useful when a team wants the skill version to travel with a repository.

## Other Agent Systems

Other agent systems may use different skill directories, instruction folders, policy files, or prompt libraries. Use the equivalent location for reusable agent instructions.

## How To Update

1. Run `git pull` in this repository.
2. Copy `SKILL.md` again to the installed skill folder.
3. Restart or reopen the agent session if needed.

## How To Uninstall

Delete the installed `feature-harness` skill folder.

## Note

This repository is generic. Other agent systems may use different skill directories.
