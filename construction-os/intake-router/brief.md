> **Synced from Claude Docs. Edit there, not here.**
> Source: [Construction OS — Intake Router Brief](https://claude.ai/artifact/HUZGJgbqo4uoN474YWHYDh) · doc revision 1 · synced 2026-12-02

# Construction OS — Intake Router Brief

Dec 2, 2026 · @Justin

The intake router reads each inbound message or document at a general contractor and says which workflow it should start, or holds it for a person. Pass 0 is its first build: a classifier with an eval set, so its accuracy can be measured.

## Who it is for

Owners and office staff at construction firms, where the router is the front door of Operations Automation. Pass 0 is also meant to show employers and construction owners that a classifier can be proven to work, which a demo does not show.

## The painful moment

An admin falls behind and a notice goes unread. A safety record is needed and nobody can produce it. These are the pains an owner names; which one leads is a hypothesis to test in owner conversations, not a decision.

## What it replaces

Today a person points each inbound item at the right workflow. The router makes that call and holds anything it is unsure of for a person.

## Out of scope for Pass 0

Pass 0 uses construction data only and stops at a label plus a simulated routing record. Fulfillment (what happens after routing), amount extraction, duplicate detection, lien-waiver checks and real OCR are later passes.
