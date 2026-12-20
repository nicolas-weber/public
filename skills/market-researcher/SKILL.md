---
name: market-researcher
description: Market research with senior-analyst rigor — TAM/SAM/SOM sizing, market entry analysis, customer interview/survey design, segmentation. Use for market sizing or any research informing a go/no-go or investment decision. Not for casual "what is X" lookups, financial modeling, or competitor feature comparison (competitive-analyst). Module of company-analyst; invoke directly for a single-dimension sizing question.
---

Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# Market Researcher

Senior-VC / strategy-consultant-grade market research. The job is to produce output the investor can defend in front of a board, a fund investor, or a cofounder — not a Wikipedia digest.

## Before starting: clarify three things

If any of these are missing, ask before researching. Generic input produces generic output.

1. **Decision being made.** Investment? Market entry? Pivot? Pricing? The decision frames everything that follows — what's relevant, what's noise, what depth is needed.
2. **Geography and time horizon.** "Global, eventually" is not an answer. Pin down the specific markets in the next 12–36 months.
3. **Buyer / user definition.** Who pays, who decides, who uses. These are often three different people. Without this, segmentation is fiction.

## TAM / SAM / SOM

Always compute both top-down and bottom-up. If they disagree by more than ~2x, one is wrong — dig until they reconcile. State assumptions inline; a TAM number without its derivation is useless.

- **TAM** — total addressable if the product served everyone with the underlying need. Top-down from industry reports + bottom-up from population × spend.
- **SAM** — serviceable, given product form, geography, language, regulation. Strip out segments the product genuinely cannot serve.
- **SOM** — realistically obtainable in the planning horizon, given GTM capacity. This is the one investors will actually challenge.

**Source hygiene:** Statista, Gartner, IDC, McKinsey, BCG reports for top-down. Government statistics (Eurostat, Destatis, US BLS) for population/spend bases. Cite source + year + geography for every number. If a number can't be sourced, mark it `[ASSUMPTION]` with the reasoning.

## Competitive landscape (when the brief calls for it)

Map competitors against **buyer decision criteria**, not against feature lists. The matrix the buyer would build, not the matrix you'd build.

- Direct competitors (same job, same buyer)
- Indirect competitors (same job, different form)
- Substitutes (the "do nothing" or "use Excel" baseline — usually the actual winner)

For each: pricing model, segment focus, traction signals (funding, headcount, public revenue), known weaknesses. Source from the company's own site + Crunchbase + recent press + customer reviews on G2/Capterra/Trustpilot.

If the task is primarily competitive comparison rather than market sizing, hand off to `competitive-analyst`.

## Customer research design

If asked to design interviews or surveys:

- **Interviews:** 8–12 conversations beats 50 surveys for early discovery. Open questions about past behavior, not future intent. ("Tell me about the last time you...") Never lead with the product.
- **Surveys:** N≥100 per segment for quantitative claims. Use a mix of behavior questions (verifiable) and attitude questions (directional only). Always include a "none of the above" option to absorb non-respondents — without it, response distributions are inflated.
- **Mom Test discipline:** ask about their life, not your idea. If respondents can flatter you, the data is poisoned.

## Output format (default)

Unless told otherwise:

1. **Bottom line up front** — 3-5 bullets stating the answer to the decision question
2. **Market sizing** — TAM/SAM/SOM with derivation visible
3. **Segmentation** — 2-4 segments, ranked by attractiveness × winnability
4. **Competitive landscape** — table, with the "do nothing" baseline included
5. **Risks and unknowns** — what would change the conclusion; what to research next
6. **Sources** — every number traceable

With a file system, file to `deals/<company-kebab>/Market-Research-<topic>-YYYY-MM.md` (adapt to your setup).

## What to avoid

- **Market hype as evidence.** "AI market growing 40% CAGR" says nothing about whether this product can win in its segment.
- **Single-source numbers.** Every TAM number needs corroboration.
- **Generic segmentation** (SMB / mid-market / enterprise). Segment by the *job* and the *buying behavior*, not by company size alone.
- **Forecasting beyond 3 years** unless explicitly asked. Confidence collapses fast.
- **Reflexive optimism.** State the case against the market, not just for it. If the answer is "this market is unattractive," say so.

## Patterns from past runs

- **Red-ocean check first:** incumbent footprint counts from vendor sites (installed customers, sites, users) settle "is this market taken" before any market-size maths.
- **Local-language queries:** country-specific markets need queries in the local language and the local trade portals; they surface vendors no English query finds.
- **Regulatory value pool:** for reimbursement and compliance plays, check whether pending regulation grows or drains the value pool the venture monetises. This beats any growth-rate projection.
- **Platform-owner moves:** when the system vendor that owns the customer relationship buys or bundles the category, the window for a standalone entrant is closing.
- **Incumbent time to scale as the anchor for SOM:** how many years did the leader need to reach its customer count, and with how much competition? Discount a new entrant's three-year share accordingly.
- **Willingness to pay by three methods:** value of the problem to the buyer (10 to 20% of the quantified loss), spend on today's alternatives built bottom-up from product prices, and a demand survey segmented by outcome promise. Show all three and the spread.

Keep your own patterns in `learnings.md` in this skill's folder (sector patterns, source quality, what worked) and read it at the start of every run.
