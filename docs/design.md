# Design

## Why Harness Engineering

Harness Engineering treats feature development as a bounded workflow with explicit memory, scope, verification, and handoff records. The goal is to reduce ambiguous agent behavior during multi-step implementation work.

中文简述：这个 Skill 的重点不是让模型更聪明，而是让 Agent 的功能开发过程可控、可验证、可恢复、可交接。

## Why Project Memory Files

Project memory files give the agent stable local context beyond the current prompt. They record planned features, progress, known failures, and decisions so future sessions can continue work without guessing.

## Why Instruction-Only

Instruction-only skills are portable across agent systems. They can guide behavior without requiring a runtime, package manager, or project-specific automation.

## Why No Scripts

The skill avoids scripts so it can be installed and audited easily. Verification commands should remain project-specific and should be documented in each project's harness files.

## Why No Automatic Push

Automatic push can publish incomplete or incorrect work. Feature Harness keeps remote publishing as an explicit human decision.

## Why Checkpoint After Every Feature

Each feature should end with updated project memory, verification results, and a clear next step. This keeps batch work recoverable and prevents partially completed features from blending together.

## Why Recovery Mode Exists

Agent sessions can be interrupted, compacted, redirected, or restarted. Recovery mode forces the agent to inspect current changes and harness records before continuing implementation.

## Why Stale Harness Detection Matters

Harness files can be copied between projects, left behind after branch switches, or become outdated. Stale harness detection prevents the agent from implementing the wrong feature from the wrong context.

## Why One-Off Experiments May Skip This Skill

Small throwaway experiments usually do not need durable project memory. Using the skill for them can add unnecessary overhead.

## How This Differs From A Normal Prompt

A normal prompt gives task instructions for one interaction. Feature Harness defines a reusable operating procedure for feature work: read memory, verify context, select scope, implement, verify, record, and stop or checkpoint.
