> **Synced from Claude Docs. Edit there, not here.**
> Source: [Construction OS — Intake Router Design](https://claude.ai/artifact/Ty2jyWxS6CKBhhiqPyywbF) · doc revision 13 · synced 2026-12-02

# Construction OS — Intake Router Design

Dec 2, 2026 · @Justin

The router reads one inbound message plus its record flags and returns labels, scores and flags; code outside the model decides hold, route and log.

## Architecture and boundaries

The spec is the source of truth. The prompt, the hold rules and the labeled set all derive from it.

![Architecture: 3 layers, 1 feedback loop](images/architecture.png)

**How the pieces work together**

1. **Spec layer.** The intent spec defines the 14 intents, the pair rules, the hold rules and the labeling instructions. Three things are derived from it: the prompt (what the model is told), the hold rules (what decision code enforces) and the labeled set (the test items and their right answers). Nothing downstream may disagree with the spec.
2. **Router, on every item.** An inbound item arrives with its record flags, such as whether a matching PO exists. The flags come from a lookup in the firm's records, typed by hand in Pass 0, and are never guessed from the text. The prompt and the item go to the LLM classifier, which returns labels with scores, a lead label and a few flags. Decision code then applies the hold rules to those labels and the record flags and produces the outcome: route to a workflow or hold for a person, with a log entry either way.
3. **Eval harness, offline.** The runner is a loop over the labeled set. For each item it gives the router's classifier and decision code the item's text and record flags, never its labels, and writes one row to `results.csv`. `score.py` then compares each row to the item's labels and reports where they differ.
4. **Same code path.** The runner calls the router's own code, not a copy, so a score describes what the real router would do.
5. **Feedback.** Every disagreement is a wrong prompt, a wrong spec or a wrong label. The spec is fixed first, then the prompt, and the run is repeated.

An example. A subcontractor emails a pay application with an extra-work line, and the record flags say there is no executed Exhibit B. The classifier labels it sub\_pay\_app first and sub\_change\_tm second. Decision code sees a sub\_pay\_app with no executed Exhibit B and holds it for a person. In an eval run, the runner does the same with a labeled item, and `score.py` checks the lead and the label set against what the labeler wrote.

![Runtime pipeline: 4 steps, 3 outcomes](images/runtime-pipeline.png)

The model only classifies; it never holds, routes or files. Hold rules, the $2,500 line and the confidence floors live in decision code outside the model, so they can be tested and changed without touching the prompt. Record flags come from a lookup (typed by hand in Pass 0), are authoritative, and are never inferred from message text.

Pass 0 stops at a label plus a simulated routing record. Fulfillment, amount extraction, duplicate detection, lien-waiver checks and real OCR are later passes.

## Where it fits in Construction OS

The router is the front door of Operations Automation. That product processes what arrives and must be tracked, with invoice intake and change capture already live. Today a person points each item at the right workflow; the router makes that call and holds anything it is unsure of for a person.

It fills a gap the product documents already name: document filing and routing automation is listed as not built yet. The roadmap calls Pass 0 "Construction OS's intake router."

Pitched to an owner, it is one bounded workflow, led with whichever pain he names: an admin who is behind, a missed notice, a safety record nobody can produce. That is a hypothesis to test in owner conversations, not a decision.

One design bet to keep honest: the intent catalog, hold rules and thresholds are the client-specific parts. If they stay separable from the engine, standing up a second client means rewriting the spec and relabeling a small set, not rebuilding the router. Pass 0 is the first test of that idea.

## How we measure it

The loop is: label a set, split it, run the classifier on one half, read where it is wrong, tune, and rerun. The other half stays sealed until the end. The Intent Spec holds the full eval design; these are the choices the design rests on.

1. The labeled set splits 60/40 into dev and test, seeded and within each lead intent. Tuning uses dev only. Scripts load dev by default; test rows load only with an explicit `--final` flag, and each final run is logged.
2. Two scores: does the lead label match, and does the full label set match.
3. Every disagreement is sorted into prompt, spec or label error. The spec changes first; the prompt follows.
4. The sealed test half runs once, at the end. Precision is reweighted by monthly volume, because receipts are about 43% of real traffic and safety incidents about 0.3%.

A wrong guess does not cost the same in each direction. Missing a safety\_incident is far worse than over-flagging one, so confidence floors are set by cost tier in decision code, and the 150-item routine pool is scored only for false safety\_incident and contract\_notice labels.

**What score.py reports**

| Measure | What it tells you | When |
| --- | --- | --- |
| Lead match | Did the model pick the right lead intent, the one that decides routing | Every dev run |
| Label-set match | Did the full set of labels match | Every dev run |
| Disagreement list | Each miss, to sort into prompt, spec or label error | Every dev run |
| Confusion matrix | Which intents get mistaken for which; points at the pair rules that need work | After the first scored run |
| Safety\_incident recall | Of the real safety incidents, how many the model caught; the costliest miss, so it is read on its own | After the first scored run |
| Hold agreement | Whether decision code's hold matches `expected_hold` | Once decide.py exists |
| Routine-pool false positives | Routine items wrongly labeled safety\_incident or contract\_notice | Once the 150-item pool exists |
| Volume-reweighted precision | Precision as real traffic would see it | Sealed test run only |
| Confidence method comparison and threshold plot | Which confidence measure to trust, and where the floors go | Later |

## Classifier prompt design

The prompt is derived from the intent spec, and the spec stays the source of truth: change the spec first, then the prompt. The prompt text lives in the Classifier Prompt doc and as `prompts/spec_prompt.md` in the code repository; the output-format choices are in the decision log below.

| Block | What it holds | Comes from |
| --- | --- | --- |
| Instructions | Role, how to classify, scoring factors, lead order, record-flag behavior, injection handling, the unsure rule | Spec labeling instructions |
| Intents | The 14 wave-1 intents: what it is, signals, rules, inputs needed | Spec intent table |
| Pair rules | The 19 boundary rules between easily confused intents | Spec pair-rule table |
| Output format | JSON fields, four rules, one worked example | Decided during the build |
| Message | Source, sender role, job stage, thread, record flags, text; placed last | Labeled-set schema |

Left out on purpose: the Handling lines and SOP numbers, the cost table, the volumes, and the hold rules, which live in decision code. The model classifies; it never holds, routes or files.

## Models and the live demo

Two goals are not built yet; both shape the design now so the first code does not close them off.

**Model comparison.** The model is a setting, not a fixture. The same prompt and the same dev items should run on different models and be scored the same way, so each results row records which model produced it. Which models to compare, and how the comparison is reported, is a later milestone.

**Live demo.** A live, public demo of the router, in the way the demo agent was built, is a later slice. It would call the same classifier and decision code the harness does, not a separate copy. Its design, including what an unfamiliar visitor may paste in, gets its own `<slice>-design.md` before any build.

## Decision log

Decisions made so far, newest first. Roll-ups from the code repository add rows; nothing is added without Justin's approval.

| Date | Decision | Why |
| --- | --- | --- |
| 2026-12-02 | The test half is sealed by rule: scripts load dev rows only, test rows load only with `--final`, each final run is logged, and nobody prints or inspects a test row | Tuning on the test half would make the final score meaningless |
| 2026-11-04 | Hold is never in the model's output; decision code owns hold, route and log | One owner for the decision, so errors can be traced |
| 2026-11-04 | `labels` is a list of intent plus classification\_confidence, never empty | The scorer and decision code always have something to read |
| 2026-11-04 | `lead` is one of the labels, chosen by precedence (safety\_incident, then contract\_notice), then pair rules, then highest confidence | Ties in score cannot decide it |
| 2026-11-04 | `flags` holds dispute\_language, decision\_capture, outbound\_notice\_needed and backcharge, empty when none | Same values as the labeled set's flags column |
| 2026-11-04 | `deferred_intent` is yes or no; the nine deferred intents are named in the prompt | Cannot be scored until wave 2 |
| 2026-11-04 | `model_directed` is quoted text or null, scored as present or absent | Free text cannot be compared exactly |
| 2026-11-04 | The item id is not in the model's output; the code attaches it | An id is plumbing, not a judgment |
| 2026-11-04 | The labeled set splits 60/40 into dev and test; tuning uses dev only | A held-out half is the only honest measure of the final prompt |

## Open design questions

- Filing flag: left out of the model's output for now, because the spec files every item and it would flag all of them.
- Deferred intents in the prompt: name the nine by definition, or accept that those items are scored separately.
- Product capability: the product spec has no capability for the router, only COS-CAP-01. Does it get its own?
- Models: which to compare, and how the comparison is reported (see Models and the live demo).

Spec-level calls stay in the Intent Spec: receipt ingest, the complaint log and the dispute flag are open in its section 8. One rule is not in the spec yet: a photo with no caption has no text to read, so it is held, and that rule needs to go into the spec.
