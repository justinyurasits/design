---
type: readme
status: current
---

# Intake router (Pass 0)

Design docs for the Construction OS intake router: an intent classifier and router, built with an eval set so its accuracy can be measured. Pass 0 uses construction data only and stops at a label plus a simulated routing record.

## Where things stand

Prototype. The spec, the 350-item labeled set and the classifier prompt are written; the first scored run is next. The plan has the work still ahead.

**Code:** [construction-os-intake-router](https://github.com/justinyurasits/construction-os-intake-router) holds the code, the labeled set (`data/labeled_set.csv`) and the prompt that runs (`prompts/spec_prompt.md`).

## The docs

| File | What it is |
| --- | --- |
| [brief.md](brief.md) | Who the router is for, the painful moment, what it replaces, and what Pass 0 leaves out. |
| [spec.md](spec.md) | The source of truth for the 14 intents, the pair rules, the hold rules and the labeled set. Its Handling lines still carry SOP IDs. |
| [design.md](design.md) | The architecture, how the router fits Construction OS, how it is measured, the prompt design, and the decision log. |
| [plan.md](plan.md) | The work still ahead, each milestone with an exit criterion. |
| [build-log.md](build-log.md) | What happened, in order, and what each finding changed. |
| [classifier-prompt.md](classifier-prompt.md) | The full prompt the router sends to the model, with a version log. Derived from the spec; change the spec first. |

## Where things live

Claude Docs are the working copies of the synced files above; edit them there. The files in this folder are the reviewed copies, synced by pull request and never edited by hand. `../../DOCS.md` links each one to its Claude Doc.

The diagrams are static PNG snapshots in `images/`. Re-export them when the drawing changes.

## Before publishing

This repository is public, so anything added here is published.

- Keep material at architecture level: no colleague names, SYSIDs or internal URLs, and no real customer utterances.
- Nothing from Citizens goes into Pass 0, and no distinctive Citizens workbook names are reused.
- The spec's Handling lines still carry SOP IDs. Strip them in the Claude Doc and re-sync before the spec is shared outside this repository.
- The spec is the source of truth. Change the spec, then the prompt, never the reverse.
