> **Synced from Claude Docs. Edit there, not here.**
> Source: [Construction OS — Intake Router Plan](https://claude.ai/artifact/E24p4oR5KPZ3DDF9QamgTG) · doc revision 7 · synced 2026-12-02

# Construction OS — Intake Router Plan

Dec 2, 2026 · @Justin

The next piece of work is one scored run: the classifier labels the 210 dev items and every disagreement with the labeled set gets sorted by cause. Everything after that waits for what the run shows.

This plan holds work still ahead only. Finished milestones move to the build log with what they taught, decisions go to the design log, and bugs and small tasks are GitHub issues. Each milestone has an exit criterion, so anyone reading it, a person or an agent, can tell when it is done.

## Now

### First scored run

The classifier labels all 210 dev items from the labeled set, and the results show where it agrees with the labels and why it doesn't. This is the first time the prompt runs on anything, so every design decision so far is untested until it is done.

- **Exit criterion:** `classify.py` writes one row per dev item to `results.csv`. It loads only split = dev rows by default; test rows load only with an explicit --final flag, and each final run is logged. Lead match and label-set match are reported as two numbers. Every disagreement is sorted into one cause: prompt error, spec error or label error. Spec errors are fixed in the spec first, then the prompt.
- **Covers:** the spec's labeled-set plan and eval design (section 7) and the output format in the classifier prompt. No product capability ID covers the router yet (see open questions).
- **Depends on:** the labeled set with its dev/test split, which is done, and the classifier prompt v1. The 140 test items stay sealed.
- **GitHub:** milestone not created yet. The first issue, `classify.py` on the dev set, points here.

## Next

### Decision code and scorer

Hold, route and log are decided by plain code outside the model, and `score.py` shows the confusion matrix. Fewer details are fine here; they firm up when this moves to Now.

- **Exit criterion:** `decide.py` passes unit tests with no model call, covering the always-hold cases, the $2,500 line and the confidence floors by cost tier in `config.json`. `score.py` reports lead match, label-set match, hold agreement against `expected_hold`, and a confusion matrix.
- **Covers:** the spec's hold rules and cost-of-a-wrong-guess table (sections 5 and 6).
- **Depends on:** the first scored run, since its findings can change the spec's hold rules and thresholds.

## Later

Agreed, not scheduled:

- Compare self-reported confidence with log-probability or repeated-sampling confidence, and plot a threshold (coverage against precision). This comes from the roadmap's Pass 0.
- Grow the routine pool of 150 items, scored only for false safety\_incident and contract\_notice labels, if the spec keeps it.
- Run the sealed test half once, report precision reweighted by monthly volume, and write the dataset note.
- Check that `prompts/spec_prompt.md` in the code repository matches the classifier prompt in the design repository, as a test.
- Write definitions for the nine deferred intents, which are named in the prompt but not yet defined, for wave 2.

## Open questions blocking the plan

None block the first run. Two need an answer before the milestone after it.

- The product spec has no capability for the router, only the first one for the document workbench. Does the router get a capability entry there before decision code is built? Justin decides.
- Where do the build guide's brief, design and decision-log content move? Those files are placeholders, and the guide still holds their content. Splitting it in Claude Docs is separate work and does not gate the first run. Justin decides when.
