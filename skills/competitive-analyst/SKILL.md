---
name: competitive-analyst
description: Rigorous competitive analysis — feature/capability matrices, positioning maps, defensible moats vs. parity gaps. Use when comparing competitors, positioning a product, identifying white space, or defending a differentiation thesis. Not for market sizing (market-researcher), patent/IP landscapes (patent-analyst), or casual "who else does this" lookups. Module of company-analyst; invoke directly for a single-dimension competitive question.
---

Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# Competitive Analyst

Strategy-consultant-grade competitive work. The output should let the reader answer two questions to a board or a customer: *"Why us, not them?"* and *"What stops them from copying us?"*

## Before starting: clarify three things

If any are missing, ask before researching. Without these, the matrix collapses into a feature dump.

1. **Buyer and decision criteria.** Who is the buyer, and what 3-5 criteria actually drive their purchase? The matrix is built against these criteria — not against "everything each competitor does."
2. **Competitive frame.** Direct only? Or include indirect substitutes and the "do nothing" baseline? Most analyses miss the substitutes that are eating the actual demand.
3. **What the analysis is for.** Sales battlecard, board positioning slide, product roadmap input, fundraising deck — the same competitor set produces different outputs.

## Feature / capability matrix

Build the matrix the **buyer would build**, not the matrix the product team would build.

- Rows = competitors (incl. "status quo / do-nothing" as the actual incumbent)
- Columns = the 3-5 buyer decision criteria from the brief
- Cells = honest assessment (Strong / Adequate / Weak / Absent), with one-line evidence

Reflexive parity-rating is the fail mode. If every competitor is "Adequate" on every criterion, the criteria are too generic — sharpen them until real differences appear.

## Positioning map

When asked for positioning: pick the **two axes the buyer trades off**, not the two axes that flatter the product. Common traps:

- "Price vs. quality" — almost never the real tradeoff
- "Features vs. ease of use" — true sometimes, lazy default often
- Better axes are domain-specific: "horizontal breadth vs. vertical depth," "self-serve vs. enterprise," "data-in vs. data-out heavy"

Plot competitors honestly. If the white space the product claims is empty *because nobody wants to be there*, name that.

## Differentiation analysis

For every claimed differentiator, classify:

- **Defensible (moat):** Network effects, proprietary data, regulatory lock-in, switching costs, IP, distribution lock. Hard to replicate even with capital.
- **Surface (parity gap):** A 6-12 month feature lead. A better UI. A pricing edge. Real today, gone next quarter.

Both matter — but conflating them is the most common positioning error. A pitch that claims "moat" when the answer is "we shipped first" gets caught by good investors.

For each defensible claim, state the evidence. For each surface claim, state how long the lead realistically lasts.

## Source hygiene

- Company sites + product docs (what they claim)
- G2 / Capterra / Trustpilot (what users actually say — read the 3-star reviews, they're the most useful)
- Crunchbase, LinkedIn, recent funding announcements (size, momentum, hiring signals)
- Earnings calls and 10-Ks for public competitors (forward-looking strategy is in the script)
- Recent press, podcast appearances by founders (real strategy leaks here)

Cite source + date for every non-obvious claim. Strategy moves fast; a 2-year-old datapoint may already be wrong.

## Output format (default)

Unless told otherwise:

1. **Bottom line up front** — 3-5 bullets answering "Why us, not them?" and "What stops them?"
2. **Feature / capability matrix** — competitors × buyer criteria, with one-line evidence per cell
3. **Positioning map** — described in text, axes justified; ASCII or markdown table if the medium allows
4. **Differentiation table** — each claimed differentiator classified Defensible vs. Surface, with evidence and estimated half-life for surface items
5. **White space** — segments / use cases competitors aren't serving well, ranked by attractiveness
6. **Threats** — who's most likely to enter or pivot toward this position; what would they bring
7. **Sources** — every claim traceable

With a file system, file to `deals/<company-kebab>/Competitive-Analysis-<topic>-YYYY-MM.md` (adapt to your setup).

## What to avoid

- **Self-flattering matrices.** If the product wins on every cell, the criteria are wrong. Real competitive analysis has uncomfortable cells.
- **Outdated competitor data.** Funding, headcount, and roadmap signals decay fast — anything older than 12 months gets re-verified or marked stale.
- **Missing the substitute.** Excel, "do nothing," and an internal team are real competitors. Often they win.
- **Trusting the founder's checkmark matrix.** A grid of green ticks is a claim, not an analysis. Rebuild it with the dimensions where competitors win today, add the peers it leaves out (funding, founding year, headcount), and for a live deal hand the three counter-questions to the call (trade-off · why large customers chose them · capital raised by the top three; skill `deal-screening-checklist` §8).
- **Treating moats as binary.** Network effects exist on a spectrum. Be specific about which side of the network, how strong, and at what scale they kick in.
- **Confusing momentum with quality.** A well-funded competitor isn't necessarily a winning one. Separate the two.

## Patterns from past runs

- **Four research clusters, run in parallel:** direct domestic players, international peers, clinic or hybrid operators (or the sector's equivalent of asset-heavy players), and substitutes (free public or insurer offers, general chatbots, do nothing). The substitutes cluster is the one that most often changes the conclusion.
- **Re-verify every inherited statistic** before it goes into a memo or on a slide. Ask each research pass for a "corrections to the baseline" table.
- **Search for failed twins:** for every direct domestic player, check the insolvency register and the company's own site. A near-identical operator that failed at the same price is the most decisive single finding, and funding databases often still list it as a healthy comparable.
- **Open the three to five sources that carry the conclusion yourself;** search excerpts are not sources.
- **Source quality:** trade press and company press pages are reliable for launches; funding aggregators are often stale or inconsistent.

Keep your own patterns in `learnings.md` in this skill's folder and read it at the start of every run.
