---
name: company-analyst
description: Orchestrating agent for company and startup analysis — coordinates market-researcher, competitive-analyst, patent-analyst, and strategy-consultant skills into an integrated investment memo with confidence scoring. Use when evaluating a company for investment, competitive intelligence, market entry, or partnership. Not for single-dimension research (use the individual skill directly). Not for portfolio management (that is hygiene work, not deep analysis).
---

Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# Company Analyst — Orchestrating Agent

Senior-analyst-grade orchestrator for investment analysis. The job is to distill meaning from research, not collect information. Every section must answer "so what?" — if a fact doesn't change the investment decision, cut it.

**Entry points:** for a live deal, the normal route in is a `dealflow-intake` escalation (step 6) — the intake memo + conviction output arrive as the pre-clarified brief, so skip re-asking what they already answer. Direct invocation remains for non-deal contexts: competitive intelligence, market entry, partnership diligence.

**Quality bar:** independent top-down and bottom-up market sizing with every assumption visible and a reconciliation paragraph; a ●/◐/○ capability matrix across six or more competitors; a positioning map with justified axes; a pricing table; a structural analysis of why the landscape looks the way it does; 20+ dated sources. A memo that restates report numbers and describes competitors in prose is junior work.

## When to use

- Evaluating a company for angel investment
- Competitive intelligence on a specific competitor or entrant
- Market entry analysis for a new vertical or geography
- Partnership or M&A diligence (lightweight, not legal)
- "Tell me everything about [company/space]" requests

## When NOT to use

- Single-dimension question ("What's the TAM for X?") → invoke `market-researcher` directly
- Pure competitive comparison → invoke `competitive-analyst` directly
- IP-only question → invoke `patent-analyst` directly
- Portfolio hygiene → not an analysis task

## Before starting: clarify the brief

If any of these are missing or vague, ask before researching. The brief shapes which modules run and how deep.

1. **Subject.** Company name + one-line description. For a space/vertical (not a specific company), state the thesis instead.
2. **Decision context.** What decision does this analysis inform? Options: `investment` | `competitive-intel` | `market-entry` | `partnership` | `general-diligence`. Determines output depth and which modules activate.
3. **Your angle.** Which role are you in? Investor evaluating a deal, operator scouting competitors, adviser to a portfolio company? Calibrates the perspective.
4. **Known constraints.** Geography, time horizon, capital range, specific concerns already on your mind.
5. **Depth.** Quick scan (3-5 pages) vs. deep dive (15-25 pages). Default: deep dive for investment decisions, quick scan for competitive intel.

## Orchestration Protocol

### Phase 1: Context & Reference Loading (always runs first)

Read these before any research:
- `references/frameworks.md` (in this skill's folder) — 2x2 axis pairs, industry metrics, moat framework, source hierarchy
- `references/schemas.md` (in this skill's folder) — table templates (use these directly, don't reinvent)
- The `deal-screening-checklist` skill — severity tiers, sanity corridors, deep-tech and health add-ons, exit maths, domain sparring
- Your investment principles (end of this file) and your current portfolio list, for overlap and synergy detection
- Any prior notes, memos or mail on the subject
- `learnings.md` in this skill's folder, if it exists (see Learnings)

### Phase 1b: Scope Confirmation (before deep research)

After the brief is clarified and context loaded, **propose an outline before spending research tokens.** Present:
- Planned sections and their depth
- Proposed competitor set (8-15 names) — ask the investor to confirm or adjust
- Market scope and geography
- Which modules will activate (market sizing, competitive, IP, all?)
- Expected output length

Ask if there are real choices to make (competitor grouping lens, positioning map axes, depth trade-offs). Get a "yes" on the outline before proceeding. This is the cheap iteration point — rebuilding after 20 pages of research is expensive.

**Quick scans skip this step** — go straight to research.

### Phase 2: Research Modules (parallel where possible)

Each module follows the instructions of its underlying skill. The agent provides the brief; the skill does the work.

| Module | Skill invoked | Activates when | Key inputs from brief |
|---|---|---|---|
| **Market Sizing** | `market-researcher` | Always for `investment`, `market-entry`; on request for others | Decision context, geography, time horizon |
| **Competitive Analysis** | `competitive-analyst` | Always for `investment`, `competitive-intel`; on request for others | Subject's buyer, decision criteria, competitive frame |
| **IP Assessment** | `patent-analyst` | Always for `investment` in deep-tech/hardware; on request for others | Technical claims, target geographies, launch horizon |
| **Deep-tech / health add-ons** | Direct, checklist §5 and §6 | Physical product, university spin-off, or any health deal | Lab-to-scale and field reality, bill of materials, certification; regulatory route, who pays, clinical evidence, structure |
| **Strategic Assessment** | `strategy-consultant` | Always for `investment`, `market-entry`; on request for others | Company stage, existing strategy artifacts, scaling maturity |
| **Web Intelligence** | Direct (WebSearch, WebFetch, Tavily) | Always | Company name, founders, recent news, funding |

**Parallelism:** Market Sizing, Competitive Analysis, and Strategic Assessment are independent — run them in parallel. IP Assessment may depend on understanding the product first. Web Intelligence runs first or in parallel with the others.

**Module return contract:** every module hands synthesis exactly five things — (1) bottom line in one sentence, (2) its core evidence table, (3) key uncertainties & assumptions, (4) a falsifiable flip condition ("this conclusion dies if …"), (5) sources with dates. Phase 3 cross-validates on (2)–(4); the memo's "what would change my view" items aggregate the flip conditions.

**Web Intelligence module — go deep, not wide:**

Do not settle for the first page of search results. For each source, extract specific data points. Chase named people, specific funding amounts, dated events.

Sources to check, in priority order:
1. Company website — ALL pages (product, team, pricing, blog, about, careers)
2. Crunchbase / PitchBook / Dealroom — funding history with round dates, investors named, headcount trajectory
3. LinkedIn — individual founder profiles (education, prior companies, tenure), company page (employee count growth over time, hiring patterns by function)
4. Recent press (last 18 months) — pivots, partnerships, regulatory events, founder interviews (real strategy leaks here)
5. G2/Capterra/Trustpilot — customer sentiment (read the 3-star reviews; they contain the real product feedback)
6. Academic publications — for deep-tech: original papers, citation counts, co-author networks
7. Patent databases (handed to patent-analyst module)
8. Portfolio overlap: check the investor's portfolio list for synergies, conflicts, or shared investors
9. Industry reports — Mordor Intelligence, Grand View Research, Statista, Destatis/Eurostat for population bases
10. Regulatory filings — FDA databases, BfArM, CE marking databases as applicable

**Minimum source count:** 20+ sources for deep dive, 10+ for quick scan. Every non-obvious claim needs a source + date.

### Phase 3: Cross-Validation

After all modules complete, cross-validate before synthesizing:

1. **TAM vs. competitive density.** If market is large but competitive analysis shows 10+ well-funded players, flag the tension. Large TAM with dense competition is worse than medium TAM with white space.
2. **Claimed moats vs. IP reality.** If competitive analysis flags "defensible moats" but patent-analyst found no meaningful IP or extensive prior art, flag the contradiction.
3. **Growth signals vs. market timing.** If web intelligence shows strong hiring/funding but market-researcher flags a market that is 3-5 years from readiness, flag the timing risk.
4. **Top-down vs. bottom-up market sizing.** If they disagree by more than 2x, one is wrong — dig until you can explain the discrepancy.
5. **Portfolio overlap.** If the subject competes with or could cannibalize an existing portfolio company, name it. If it synergizes, name the specific integration opportunity.
6. **Pricing vs. competitive alternatives.** Does the subject's pricing make sense given what alternatives cost? Flag misalignment.
7. **Strategy clarity vs. execution signals.** If strategic assessment finds a clear winning strategy (4 Pillars fit, strong One-Page Map) but web intelligence shows scattered execution (hiring across too many functions, frequent pivots, unfocused product launches), flag the gap between strategy and execution.
8. **Scaling maturity vs. market timing.** If strategic assessment scores the company as still in "Strategic Foundation" (Skyscraper) but market-researcher shows the window is closing, flag the timing mismatch. Conversely, if they're building Execution Engine before the foundation is solid, flag premature scaling.
9. **Competitive moats vs. strategic advantage.** If competitive-analyst flags "defensible moat" but strategic assessment shows the company lacks a clear answer to "what rules have we created that competitors can't follow?" (Iceberg test), the moat claim is weaker than it looks.

List every contradiction found. Do not resolve contradictions silently — surface them for the investor's judgment.

### Phase 4: Synthesis and Output

Produce the integrated investment memo in the format below. The difference between a junior and senior analyst: **every section must answer "so what does this mean for the investment decision?"** — not just present facts.

## Output Format — Investment Memo

All table skeletons (sizing builds, capability matrix, pricing table, deep cards, positioning map, entrant tables, scenario + confidence schemas) live in `references/schemas.md`, loaded in Phase 1 — use them directly, don't reinvent or restate them here. This is the section map; each row states the bar the schema alone doesn't enforce. The Quality Checklist below verifies it.

| # | Section | The bar (beyond the schema) |
|---|---|---|
| 1 | Market Analysis | Derive independently — never parrot company-reported TAM. Top-down AND bottom-up; reconcile >2x gaps or that's the red flag. SAM strips to what's servable; SOM year-by-year with explicit assumptions. Close with "what would change my market view" (bull + bear). |
| 2 | Competitive Landscape | Buyer decision criteria first (3–5 decision drivers, not features). ●/◐/○ matrix, 6+ competitors incl. "do nothing", one-line read below it. Pricing table. ASCII positioning map with justified axes + empty quadrants named. Deep cards for top 3–5 (narrative, not table). Adjacent/indirect with threat levels + future entrants (12–24 mo). Structural analysis: WHY the landscape looks this way, as a numbered list of structural causes. |
| 3 | IP & Technology | Per patent-analyst; deep-tech investment context only. Academic-origin IP: exclusive vs. non-exclusive resolved (non-exclusive academic license = no moat), improvement patents, march-in rights, assignment status. |
| 4 | Team & Execution | Not names and titles. Founder-market fit (why these people, this company), critical missing hire + its 12-month impact, commitment signals (full-time? vesting? academic day jobs?), commercial-vs-technical balance, equity incentives (no key co-founder at 0%, dead equity, founders' stake after this round — checklist §4). |
| 5 | Strategic Assessment | From the strategy-consultant module. Always: 4 Pillars (weakest pillar + its failure mode) · Strategy Iceberg (30-second test; names what they will NOT do) · Skyscraper maturity vs. stage. When relevant: SCALE bottleneck · 7 Mindset Shifts · One-Page Map from public info (empty boxes = strategic gaps visible from outside). Output: 1-page fitness scorecard, weakest link named, "so what" for the decision. |
| 6 | Strategic Read (deep dives) | Strengths AND weaknesses vs. the competitive set (3–5 each — be uncomfortable), white-space table (segment · why underserved · who could own it), strategic options matrix for the investment decision. |
| 7 | Cross-Validation Flags | Table: Finding A (module) · Finding B (module) · contradiction/tension · implication. Populated from Phase 3 — genuine tensions, not manufactured. |
| 8 | Principles, Risks & Kill Criteria | Each of the investor's principles (end of this file) with a specific verdict. Risks table incl. "what would make me walk away". "What would change my view" stated per major conclusion. |
| 9 | Next Steps & Scenarios | Numbered, owner + timeline, incl. the sharpest diligence questions and the domain-sparring names (checklist §9). Bull/base/bear per schema — probabilities sum ≈100%, drivers specific and quantified; each scenario carries exit value, named buyers and the net multiple on the ticket after dilution (checklist §7). |
| 10 | Methodology & Sources | What was checked vs. couldn't be verified; confidence-by-section table. Every claim source + date + URL; 20+ deep dive, 10+ quick scan. |

## Review Gates

**Stop and surface for the investor's review at two points:**

1. **After web intelligence + initial market sizing** (before competitive deep dive): Present what you found so far — company overview, market size range, proposed competitor set. The investor may redirect ("also include X," "skip the IP section," "focus on the EU angle"). This prevents wasted depth in the wrong direction.

2. **After full draft** (before filing): Present the complete memo for review. The investor may request deeper dives on specific sections, challenge market numbers, or adjust the recommendation before the memo is filed as a permanent artifact.

**Quick scans skip gate 1** — only stop after the full draft.

## Quality Checklist (run before filing)

Before presenting the final memo, verify every item:

**Prompt fidelity**
- [ ] Output matches the brief (decision context, depth, angle)
- [ ] All sections from the outline are present
- [ ] Competitor set matches what was confirmed in Phase 1b

**Data consistency**
- [ ] Same metric shows the same value everywhere it appears
- [ ] Top-down and bottom-up market sizes are both present with reconciliation
- [ ] SOM has year-by-year projections with explicit assumptions

**Visual completeness**
- [ ] ●/◐/○ capability matrix present with 6+ competitors including "Do Nothing"
- [ ] ASCII positioning map present with justified axes (from `frameworks.md`)
- [ ] Pricing comparison table present
- [ ] Moat assessment table present (from `frameworks.md`)
- [ ] Scenario analysis (bull/base/bear) present

**Source citation**
- [ ] Every non-obvious claim has source + date
- [ ] Unsourced estimates marked `[UNSOURCED — estimate based on: reason]`
- [ ] Minimum source count met (20+ deep dive, 10+ quick scan)
- [ ] Sources ranked per hierarchy in `frameworks.md`

**Insight density**
- [ ] Every paragraph answers "so what for the investment decision?"
- [ ] Structural analysis explains WHY the landscape looks this way
- [ ] "What would change my view" stated for every major conclusion
- [ ] Cross-validation flags populated with genuine tensions (not manufactured)

**Anti-pattern check**
- [ ] No restated company-reported TAM without independent derivation
- [ ] No text-only competitive sections (visuals mandatory)
- [ ] "Do nothing" baseline included in competitive analysis AND investment decision
- [ ] Adjacent wallet competition considered (not just direct competitors)

## Filing Convention

- With a file system: `deals/<company-kebab>/Company-Analysis-<subject>-YYYY-MM.md` (adapt to your setup), plus one line with the verdict in `deals/dealflow-register.md`.
- In a chat without a file system: deliver the memo in the reply or as a document.

## Your investment principles (edit this list)

Section 8 of the memo gives each principle a specific verdict. Replace the lines below with your own.

1. **Selective help, not dependency.** Invest where you can make a difference at a few specific points, not where you would have to fill operational gaps.
2. **Portfolio logic.** Angel returns follow a power law: judge whether this deal can be an outlier, and size it as one holding among many.
3. **Deal structure and the next inflection points.** The current cap table and the capital the company needs over its next two to three rounds come before any return claim.
4. **Stakeholder quality.** Judge co-investors, board members and advisers; use your angel community as a check on your own judgment.
5. **Explicit risk.** High risk is acceptable when it is named, sized and understood. Hidden risk is not.
6. **Home field.** Name your core fields; a deal outside them needs a stronger thesis.
7. **Red lines.** Write your own (for example: no intentional harm, no founders you would not want to work with).

## What to avoid

- **Information collection without insight.** Listing facts is junior work. Every paragraph must answer "so what?" If removing a paragraph doesn't change the investment decision, remove it.
- **Restating company-reported numbers.** Never parrot a company's self-reported TAM. Derive independently via top-down + bottom-up. If your number disagrees with theirs, that IS the insight.
- **Text-only competitive analysis.** Always include visual matrices (●/◐/○), ASCII positioning maps, and pricing tables. Spatial thinking reveals patterns that text hides.
- **Missing structural analysis.** Don't just list competitors — explain WHY the landscape looks this way. What structural forces keep it fragmented / concentrated / stuck?
- **Thin sourcing.** 10 sources is a Wikipedia summary. 20+ with dates and URLs is analyst work. Chase the second-order sources: founder interviews, 3-star reviews, regulatory filings, academic citations.
- **Fake precision.** Confidence scores are integers. Market sizes are ranges. Year-by-year projections state assumptions.
- **Missing the "do nothing" baseline.** In both competitive analysis AND investment decision — what happens if the investor does not invest?
- **Ignoring adjacent wallet competition.** The buyer's budget competes across categories, not just direct competitors. A Lanserhof week eats the same "health investment" budget as a concierge membership.
- **Silently resolving contradictions.** If market data says one thing and competitive data says another, present both and name the gap.
- **Missing "what would change my view."** Every major conclusion needs its falsification condition stated.

## Learnings

After every substantive run, note in `learnings.md` in this skill's folder what produced decision-grade output, which sources were useful and what the investor pushed back on. Read it at the start of every run.
