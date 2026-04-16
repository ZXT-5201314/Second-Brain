# Workflow: Obsidian + Codex Review Loop

This document explains the actual operating loop behind the private vault.
It describes what is manual, what is Codex-assisted, and what is supported by the `journal-review` module.

## Goal

The goal is not to automate a life.
The goal is to make a private Markdown vault easier to revisit by turning raw notes into structured review outputs.

In short:

`raw capture -> bounded review -> writeback -> later revisit`

## Operating Loop

### 1. Raw capture in Obsidian

Raw material is written in Obsidian and stored as Markdown.

Typical raw inputs include:

- daily diary notes
- date-prefixed notes with titles
- project fragments
- research notes

At this stage, the priority is low-friction capture.

### 2. Sync across devices

A sync layer keeps the vault writable from more than one device.
This matters because a private system becomes unreliable if capture only works in one place.

### 3. Codex-assisted organization and review

Codex is used on bounded sections of the vault instead of the whole vault at once.

Examples of bounded scopes:

- one time window of diary notes
- one project folder
- one topic area

This keeps the evidence range explicit and the resulting output easier to inspect.

### 4. Slot-based review generation

For recurring diary review, the workflow uses the `journal-review` module.

That module supports:

- prompt templates for `midweek`, `weekend`, and `month_end`
- a helper script to select eligible raw notes
- fixed writeback conventions

The result is a repeatable review pass rather than an ad hoc summary.

### 5. Writeback into the derived layer

Review outputs are written back into:

`10_raw/diaries & thoughts/mental assessment`

The point of this layer is to separate raw writing from review artifacts.

That makes later revisit much cheaper:

- first read the derived output
- then return to raw notes only if needed

### 6. Revisit

When looking back on a period, the review layer acts as the first entry point.
This is more practical than rereading the entire raw stream every time.

## `journal-review` Facts

The following workflow details are grounded in the current module files.

### Source contract

The review module is designed to read only bounded raw diary material.

Current source rules include:

- read Markdown notes under `10_raw/diaries & thoughts/<year>`
- treat files whose names start with `YYYY-MM-DD` as valid raw material
- include plain daily notes and date-plus-title notes
- exclude attachments, images, and non-date files
- handle cross-year windows when needed

### Prompt templates

The module currently includes:

- `prompts/midweek.md`
- `prompts/weekend.md`
- `prompts/month-end.md`

These prompts keep the output shape stable across recurring runs.

### Scope helper

The helper script is:

- `journal_scope.ps1`

It can be used to lock the candidate files for a chosen window before generating a review.

Supported windows:

- `midweek`
- `weekend`
- `month_end`

### Writeback rules

The current writeback conventions include:

- output path: `10_raw/diaries & thoughts/mental assessment`
- slot-based filename format
- update an existing same-day slot file instead of creating a duplicate

This matters because the workflow is meant to be maintainable over time.

### Scheduling conventions

The module README currently documents these schedule notes:

- midweek: Wednesday 21:00 Asia/Shanghai
- weekend: Sunday 21:00 Asia/Shanghai
- month-end: daily 21:00 check with a last-day-of-month gate

These conventions make the review cycle more regular and less dependent on memory.

## Manual vs Semi-Automated vs Module-Backed

### Manual

- writing raw notes in Obsidian
- deciding what deserves deeper review
- reading the outputs and making actual judgments

### Semi-automated with Codex

- reading bounded note sets
- organizing or compressing material into reviewable form
- generating structured outputs from explicit source windows

### Module-backed

- selecting eligible diary files with `journal_scope.ps1`
- reusing fixed prompt templates
- writing outputs back into the derived layer with stable conventions

## What This Workflow Is Not

It is not:

- a fully autonomous agent
- an always-on background operator
- a replacement for human judgment
- a public dump of private notes

It is a private review workflow with explicit boundaries.

## Privacy Boundary

This public description intentionally leaves out:

- raw diary content
- sensitive file titles inside private folders
- screenshots and attachments
- personal details that do not help explain the workflow

The point is to make the method legible without exposing the vault itself.
