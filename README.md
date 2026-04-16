# Second-Brain
# Milla Vault Workflow

I keep a highly private personal vault in Obsidian.

I do not want to publish the raw material inside it, but I do want to share the structure and workflow around it, because that part may be useful to other people building private knowledge systems.

This page is a sanitized showcase of the method I already use: `Obsidian + Codex` for capture, review, and writeback over a private Markdown vault.

## What exists today

This is not a product pitch and not a polished starter kit.
It is a real workflow with a few concrete pieces already in place:

- a vault structure that separates raw notes, project material, automation, attachments, and low-priority life admin
- a raw-to-derived flow from daily notes into review outputs
- a recurring `journal-review` module with prompts, a scope helper script, and writeback rules
- a way to revisit periods of writing without rereading the full raw stream every time

## Stack

I use a simple stack because I care more about reliability than novelty.

- `Obsidian` for Markdown capture and long-term storage
- a sync layer so the same vault can be written from multiple devices
- `Codex` for bounded review, organization, and derived outputs
- `PowerShell` for source selection in recurring reviews

For me, the split is straightforward:

- Obsidian is where raw material enters the system
- Codex is where raw material becomes reviewable again

## Workflow

My current loop looks like this:

`capture -> sync -> organize -> review -> write back -> revisit`

### 1. Capture

I write raw material in Obsidian:

- daily notes
- date-prefixed entries with titles
- project notes
- research fragments

The point at this stage is low-friction capture, not perfection.

### 2. Sync

Once sync is stable, the vault stops being tied to one device.
That matters because private systems fail quickly when capture is too inconvenient.

### 3. Organize

I use Codex on bounded parts of the vault rather than treating the whole vault as one giant prompt.

That usually means:

- a time-bounded slice of diary notes
- a project folder
- a topic-specific section

This keeps the evidence window legible and the outputs easier to review.

### 4. Review

The review layer is where the workflow becomes useful.

Instead of leaving raw notes as raw notes forever, I generate derived outputs that summarize a period, highlight patterns, and make later revisit cheaper.

### 5. Write Back

Derived outputs go into their own layer instead of polluting the raw stream.

That gives me two things:

- raw material stays raw
- review artifacts become reusable entry points

### 6. Revisit

When I want to look back, I usually start from the derived layer first.
If I need more detail, I go back to the raw notes.

That is much more practical than rereading everything from scratch.

## Vault Structure

I am only showing first- and second-level directories here.
Deeper paths and file titles are intentionally omitted.

```text
10_raw/
├─ Appendix/
├─ automation/
│  └─ journal-review/
├─ diaries & thoughts/
│  ├─ 2025/
│  ├─ 2026/
│  └─ mental assessment/
├─ ideas & research/
│  ├─ AI 现金流/
│  ├─ quant/
│  ├─ Second Brain/
│  ├─ 两会2026/
│  ├─ 数学建模/
│  └─ 神经科学与深度学习/
└─ life & trivialities/
```

How I use these sections:

- `Appendix`: images, screenshots, and other supporting attachments
- `automation/journal-review`: recurring review module, prompt templates, scope helper script, and writeback rules
- `diaries & thoughts/2025` and `2026`: raw date-based writing
- `diaries & thoughts/mental assessment`: derived review outputs written back from raw notes
- `ideas & research/*`: topic and project areas
- `life & trivialities`: low-priority life records that still belong in the vault

## The `journal-review` Module

This is the most concrete part of the workflow I can share publicly without exposing the vault itself.

The module currently includes:

- `prompts/midweek.md`
- `prompts/weekend.md`
- `prompts/month-end.md`
- `journal_scope.ps1`
- its own README with source and writeback rules

What it does:

- selects a bounded set of raw diary files for a time window
- applies a structured review prompt
- writes the output back into the derived layer
- updates an existing same-day slot file instead of duplicating it

Current windows and conventions:

- `midweek`
- `weekend`
- `month_end`

The helper script exists to lock the candidate source files before review.
The prompts exist to keep the output shape stable.
The writeback rules exist so this can become a repeatable process rather than an occasional one-off summary.

This is not an always-on autonomous agent.
It is a real review workflow with explicit scope, prompts, and output conventions.

## Why This Matters

I do not treat this as a system that diagnoses anything, and I am not claiming that it deeply understands me.

What it does do is more practical:

- it turns raw notes into something reviewable
- it helps me revisit periods of writing when thinking is noisy
- it makes emotional shifts easier to inspect without flattening everything into a single report
- it gives me a way to keep raw material private while still building a usable review layer

For me, that is the value:
better self-review, better revisit, less friction between writing and later understanding.

## Where I Want To Take This Next

Right now, the strongest part of the system is the review layer.

It can already help turn raw writing into something I can revisit.
But my longer-term goal is not to stop at review outputs.

What I want to build on top of this is a more explicit:

- evaluator layer
- value-judgment layer
- decision-support layer

In practical terms, that means moving from:

- "what happened"
- "what patterns are showing up"
- "what keeps recurring"

toward questions like:

- which direction is more worth pursuing now
- which impulses are temporary noise versus durable priorities
- what should be protected first when goals conflict
- how to make value judgments more legible before a decision is made

I am not interested in handing decisions over to a machine.
The point is the opposite:
to make evaluation and value judgment more explicit, inspectable, and reusable while keeping final agency human.

The path I have in mind is simple:

`raw notes -> review layer -> evaluator -> decision support`

Today, I have the first two layers in a real workflow.
The next step is to make the evaluator layer honest and useful.

## What Is Intentionally Private

I am sharing the method, not the material.

That means this public package does **not** include:

- raw diary entries
- exported personal notes
- sensitive attachments
- deep file titles from private folders
- anything that could expose private relationships, identity details, or vulnerable context

The vault stays private.
The workflow is what I want to make legible.

## Who This May Help

This may be useful if you are working on:

- private personal knowledge systems
- Obsidian-based review workflows
- AI-assisted reflection pipelines
- raw-to-derived note architectures
- evaluator and decision-support layers for private systems
- personal operating systems that need a review layer, not just storage

I am especially interested in talking to people who have already built something similar, even if it is messy, local, and deeply personal.

The most useful feedback for me is concrete:

- how you separate raw and derived layers
- how you scope review windows
- how you write outputs back without creating clutter
- how you design evaluator layers without turning them into fake authority
- how you keep the system honest instead of magical

That is the point of sharing this:
not to publish a private vault, but to show a real workflow that already exists and may give someone else a useful starting point.
