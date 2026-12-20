---
name: dealflow-intake
description: The single front door for new investment opportunities (deck, teaser, email thread, PDF, model) — file the sources, sweep prior context, run a 15-minute fast screen, then pre-meeting-memo + conviction-rubric, and escalate to the company-analyst deep dive when conviction warrants it or the investor says "go deep". Use when a new deal/deck/teaser lands or the investor says "analyze this deal". Not for existing portfolio companies.
---

Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# Dealflow Intake

Thin orchestrator for the intake sequence of a new angel deal. It removes two recurring costs: re-deriving the memo format each time, and re-deriving prior context that lives only in email. All analytical judgment lives in the invoked skills and in the shared check list (skill `deal-screening-checklist`: severity tiers, fast screen, sanity corridors, deep-tech and health add-ons, exit maths, domain sparring) — this file only fixes sequence, paths, and confirmations.

Paths below assume a working folder with a `deals/` directory. Adapt them to your setup. In a chat without a file system, skip the filing steps and give every output in the reply.

## Sequence

1. **File the sources — first, before any analysis.**
   Copy every fed document verbatim to `deals/<company-kebab>/sources/` with a clean dated name (`YYYY-MM-DD-<Company>-<doctype>.<ext>`, no spaces). Email threads pasted as text: save as `.md` with a sender/date header. **Confirm in one visible line immediately** (e.g. `Filed → deals/acme/sources/2026-07-02-Acme-teaser.pdf`).
   **Inputs check, same line:** if the deal came through a syndicate and no syndicate teaser is attached, look for it in the mail thread or ask once — the teaser often holds the real cap table and terms the deck omits. Note the ticket size the investor has in mind if one was named.

2. **Prior-context sweep — before reading the deck.**
   Search for the company across `deals/`, the investor's notes and mail. State the result in one line: "prior context: none" or "prior context: <file/thread> — folding in". Prior discussion often lives only in email.

3. **Fast screen (about 15 minutes)** per checklist §2: teaser first, sanity corridors, 🔴 checks only. Show the three traffic-light lines and the tendency (*Deep dive* · *Wait for milestone X* · *Pass*) in the reply before writing anything long. On *Pass* or *Wait*, write only the screen (the three lines, the tendency, the top founder questions) to the deliverable file, add the register row, and ask one question: "Screen says pass / wait for X — full memo anyway?" (recommendation marked). On *Deep dive*, go on.

4. **Run `pre-meeting-memo`** on the sources (it carries the short read, deal-terms box, thesis with why now, falsifying questions, independent number verification, premortem, exit maths, domain sparring, how-to-play). It applies the deep-tech and health add-ons of the checklist when they fit.

5. **Run `conviction-rubric`** on the memo output (1–4 scoring, flip-condition, net multiple on the ticket, sizing/portfolio-fit).

6. **Depth decision — close as intake or escalate.** State it in one visible line: `Depth: intake only` or `Depth: escalating to company-analyst deep dive`. Escalate when **any** of: conviction ≥ 3.0 and the flip-condition is researchable (market size, competitive density, IP reality); the check size or round dynamics justify full diligence; or the investor says "go deep". When escalating, hand `company-analyst` the memo + conviction output as its pre-clarified brief (subject, decision context = `investment`, the investor's angle, constraints, depth) — nothing gets re-derived. If ambiguous, ask one question.

7. **Deliverable path:** `deals/<company-kebab>/YYYY-MM-DD-pre-meeting-memo-and-conviction.md` (one file, memo + conviction). A deep-dive escalation files its own memo in the same company folder.

8. **Hypothesis log:** append the central hypothesis (confidence, predicted outcome with a date, flip-condition) and any follow-up the investor owns to `deals/hypotheses.md`, marked proposed until the investor confirms. Never auto-confirm.

9. **Register:** add the deal as a new top row in `deals/dealflow-register.md` (first seen, what it is, source, round and terms, rubric score or "screen only", analyst read with the tendency, the investor's decision, files) and refresh the counts line. Whenever the investor later decides (pass, invest, adviser, parked), update that row the same day.

## Standing rules that always apply here

- **One currency per memo** (EUR by default).
- **Stat provenance** — trace every reused number to its source before it enters the memo.
- Independent TAM/SAM/SOM before commenting on founder numbers.
- **Hygiene never decides:** cover, contact slide, layout or an early NDA request are ⚪ (checklist §1) — not a criterion and not a call question.
- If the deal is an inbound email, capture the thread per step 1 — the paste is the source document.

## Improvement loop

After each run, compare the output with the best prior memo for a comparable deal; fold gaps back into `pre-meeting-memo` / `conviction-rubric`, not into this file.
