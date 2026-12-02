> **Synced from Claude Docs. Edit there, not here.**
> Source: [Construction OS — Intake Router Build Guide](https://claude.ai/artifact/16CiqWUjxtzLMNw9B7pVM9) · doc revision 20 · synced 2026-12-02

# Construction OS — Intake Router Build Guide

Nov 4, 2026 · @Justin

## Start here

Pass 0 is the Construction OS intake router: it reads an inbound message and says which workflow it should start. The spec, the labeled set and the classifier prompt are written; the first scored run is next.

**Where things live**

- Claude Docs are the working copies: the Intent Spec, the Design, the Plan, the Classifier Prompt and this guide. Edit them there.
- The design repo (`design`, folder `construction-os/intake-router/`) holds the reviewed copies, synced by pull request. Never edit those by hand.
- The code and the 350-item labeled set live in the `construction-os-intake-router` repository.

**Where to look next**

The Intake Router Plan holds the work still ahead. The Intake Router Design holds the architecture, how the router is measured, the prompt design and the decision log.

## What we're building

Pass 0 is an intake router: it reads each inbound message or document at a general contractor and says which workflow it should start. The business term is AI intake triage; the technical term is intent classification and routing with evals.

The point is not the classifier alone. It is a classifier you can prove works: a spec that defines the intents, a labeled test set built from that spec, and a scored run that shows where it is wrong and what each mistake costs. That is the part employers and construction owners cannot get from a demo.

Pass 0 uses construction data only and stops at a label plus a simulated routing record. Fulfillment (what happens after routing), amount extraction, duplicate detection, lien-waiver checks and real OCR are later passes.

## The pieces and where each stands

The spec, the labeled set and the prompt are written; everything that runs is still ahead.

| Piece | What it is | Status (Dec 2) |
| --- | --- | --- |
| Intent spec v1 | Source of truth: 14 wave-1 intents, 9 deferred, 19 pair rules, precedence, hold rules, labeling instructions, eval design | Solid enough to build on; a few calls still open (see Open decisions) |
| Labeled set | 350 synthetic items (14 intents x 25); 21 columns | Done: 210 dev and 140 sealed test, in the code repository |
| Classifier prompt | Intent definitions, precedence, pair rules, output rule, record-flag and injection instructions | v1 complete, in the code repository; not yet run |
| Record flags | has\_matching\_po, has\_exhibit\_b, authorized\_change\_exists, within\_allowance, amount\_usd | Typed by hand in Pass 0; real lookup comes later |
| classify.py | Sends each item to the Claude API with the prompt, writes labels | Not started |
| score.py | Compares output to labels: lead match, label-set match, disagreements, confusion matrix | Not started |
| Hold and decision code | Plain code outside the model: always-hold cases, the $2,500 line, confidence floors by cost tier | Defined in spec section 6; not written |
| Dataset note | One page on how the set was built and its limits | Not started |

## Open decisions

- Receipt ingest: how receipts enter the system at all.
- Complaint log: labeling does not need it, handling does, so building\_complaint items are labeled and held for now.
- Dispute flag: does "are you going to hold this one up too?" count as dispute language?
- Deferred intents in the prompt: name the nine by definition, or accept that those items get scored separately.
- Caption-less photos: no text to read, so hold them; the rule still needs to go into the spec.
- Routine pool: keep the 150-item pool scored only for false safety\_incident and contract\_notice labels?
- Partial-payment rule (pair 11): put it in your own words.

## Ground rules for anything published

- Keep published material at architecture level: no colleague names, SYSIDs or internal URLs, and no real customer utterances.
- Nothing from Citizens goes into Pass 0, and no distinctive Citizens workbook names are reused.
- Strip SOP IDs from the spec's Handling lines before the spec leaves your workspace.
- The spec is the source of truth. Change the spec, then the prompt, never the reverse.
