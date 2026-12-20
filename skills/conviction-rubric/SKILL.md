---
name: conviction-rubric
description: Score an investment opportunity 1–4 (no midpoint) across Team, Product, Market, Execution, Fundraisability — framed by the entry terms and return shape — with a flip-condition and source-strength per dimension; surface the largest gut-vs-rubric gap as the diligence focus and a sizing/portfolio-fit call. Use when evaluating a deal, after a pre-meeting-memo, or when the investor says "score this deal / what's my conviction".
---

Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# /conviction-rubric — score conviction, find the diligence focus

Forces a stance (no fence-sitting) and routes diligence to where score and gut disagree. Pairs with `pre-meeting-memo`; logs a hypothesis for later review.

## When to run
- Evaluating a deal; after a `pre-meeting-memo`; when the investor says "score this / what's my conviction".

## How to run
1. **Frame the entry:** note the deal terms (instrument · valuation/cap · resulting ownership + dilution path) and the **return shape** — venture power-law vs infra/operator/rollup. Judge the dimensions in that light (a rollup's "Fundraisability" includes *debt* capacity; a software co's doesn't). Add the **price check** from the shared check list (skill `deal-screening-checklist` §7): net multiple on your ticket in bear / base / bull after 35–50% further dilution (50–70% for capital-heavy hardware and medical technology). A good company at the wrong price is a pass or a counter-offer, not a 3.
2. Score each dimension **1–4, no 2.5** (1 = weak/red, 4 = exceptional): **Team · Product · Market · Execution · Fundraisability**.
3. **Open dealbreakers cap the score:** a 🔴 flag from the memo that is still unanswered caps its dimension at 2 until it is answered (terms and cap-table flags land in Fundraisability, physics and intellectual property in Product).
4. Per dimension capture: **score**, **source-strength** (anecdote / founder-claim / independent), and **"what evidence would flip me"** (one notch up or down).
5. Note your **gut call** independently, then surface the **largest gut-vs-rubric gap** — that dimension is the diligence focus.
6. Verify, don't restate: any founder number feeding a score must be independently checked (tag sourced-fact / inference / open-question).

## Output
A 5-row table (dimension · score · source-strength · flip-condition) + the overall read + the **single diligence focus** (biggest gap) + a one-line conviction call with the tendency (*Deep dive* · *Wait for milestone X* · *Pass*) + a **price check** line (net multiple in bear / base / bull on the ticket, and the post-money at which the base case reaches about 3x) + a **sizing / portfolio-fit** line (core vs passion/relationship ticket, sized to the return shape and risk).

## What it logs (to `deals/hypotheses.md`, marked proposed until you confirm)
- One hypothesis: the central conviction call with `confidence` (0–100%), `predicted_outcome` (testable future state with a date), and the flip-condition. On a later run, append the pre-meeting vs post-meeting score delta.

## Rules
- **No 2.5** — every dimension takes a stance.
- Don't collapse to a single averaged score — the dimensions, the gap, and the return shape are the signal.
- One currency; € default.

Acceptance: refuses a 2.5; states entry terms + return shape + price check; caps dimensions with open 🔴 flags; outputs the largest gut-vs-rubric gap as the diligence focus + a sizing note; emits one hypothesis record with a flip-condition.
