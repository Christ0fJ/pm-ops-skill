# pm-ops

A product management operating system for Claude. Structures every interaction into one of five distinct modes, each with its own behavioral rules, autonomy levels, and quality constraints. Built on top of the ContraDoc adversarial review framework and extended into a full workflow discipline for PMs.

## What It Does

Most AI tools optimize for being agreeable. That impulse quietly degrades the quality of PM work: documents feel complete, logic appears sound, and then a stakeholder asks the one question nobody anticipated. `pm-ops` fixes this by separating cognitive modes so Claude is never trying to research, draft, critique, and communicate simultaneously.

The five modes:

- **Explore** — Map the space. Surface options and trade-offs. No recommendations.
- **Plan** — Sequence, dependencies, and decision gates. Structure, not deliverables.
- **Draft** — Produce the artifact (PRDs, user stories, metrics, comms). Every assumption flagged inline.
- **Verify** — Adversarial review (ContraDoc). Tear it apart across seven challenge axes. No hedging, no softening, diagnosis only.
- **Operate** — Day-to-day execution. Match tone to audience. Proportional to the task.

The core discipline: operate in one mode at a time, never blend modes, and run the Draft → Verify → Revise loop on anything that matters.

## Installation

Clone this repo into your Cowork skills folder, or the equivalent location for your Claude setup:

```
git clone https://github.com/Christ0fJ/pm-ops-skill.git ~/path/to/.claude/skills/pm-ops
```

Once the skill is in place, Claude will activate it automatically whenever you work on PM tasks (PRDs, roadmaps, prioritization, stakeholder comms, metric definitions, etc.) or whenever you mention "ContraDoc," "contrarian review," or "stress test this."

## How to Use It

Start a new conversation and describe what you are working on. The skill will recognize the task, confirm which mode applies, and run a checkpoint before producing anything high-stakes. Typical flow:

1. You describe the task (for example, writing a PRD for a new feature)
2. Claude confirms it is entering Draft mode and runs a checkpoint: its understanding of the problem, the structure it plans to use, key assumptions, and gaps in the inputs
3. You correct course before a single word is written
4. Draft mode produces the artifact with every assumption flagged inline, followed by a self-check covering completeness, traceability, measurability, and consistency
5. You type "ContraDoc this" or "verify" and Claude shifts into adversarial reviewer mode, running seven challenge axes against the document
6. You review findings, tell Claude which to address, and the revise loop runs until Verify has nothing meaningful left to say

The other modes work the same way. Explore for research that precedes decisions. Plan for sequencing without jumping to deliverables. Operate for the daily texture of PM work like Slack messages, Notion comments, and stakeholder updates.

## Repo Structure

```
pm-ops/
├── SKILL.md                    # Core skill definition and mode rules
└── references/
    ├── contradoc.md            # Full ContraDoc adversarial review framework
    └── templates.md            # PM prompt templates for common tasks
```

The `SKILL.md` file is the entry point. The `references/` directory contains deeper material that Claude loads on demand when a specific mode or task requires it.

## Prompt Templates Included

The templates library covers the most common PM tasks with a consistent structure (task, role, inputs, output format, constraints, verification):

- Market opportunity analysis
- Competitive analysis
- User research synthesis
- PRD generation
- User stories and acceptance criteria
- Stakeholder communication
- Trade-off analysis
- Metric definition
- Prioritization (RICE, ICE, MoSCoW, weighted)
- Notion and Slack comment responses
- Post-mortem analysis

Each template encodes lessons from previous cycles. They are starting points, meant to be adapted and refined as you notice patterns in what your own work keeps missing.

## Background

The skill grew out of the ContraDoc adversarial review framework, which is now a first-class mode inside it. The original motivation and the two-pass architecture behind ContraDoc are described in the post that started it all: [I Taught Claude to Hate My Work](https://christ0f.substack.com/p/i-taught-claude-to-hate-my-work-my).

The follow-up post, which covers the full operating system and how the five modes compound over time, explains how to get started and what changes once you run the Draft-to-Verify loop on real work.

## Contributing

This is an opinionated system. Fork it, tune it to your own failure modes, and make it yours. The compounding value comes from adding your own patterns to the constraints and templates as you notice what keeps slipping through.

Pull requests welcome for bug fixes, clarifications, and new templates that generalize across contexts. Opinions about mode structure are better expressed as forks.

## License

MIT
