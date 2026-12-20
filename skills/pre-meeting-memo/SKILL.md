---
name: pre-meeting-memo
description: Before a founder/investor/partner meeting, turn a deck/PDF/site/notes/model into a decision-grade pre-meeting memo — deal terms + meeting context, thesis, what-would-have-to-be-true, categorized falsifying questions, an independent number-verification plan, model/deck quality tells, a premortem, and a recommendation with sizing + how-to-play. Logs the central hypothesis for later review. Use when there is a deck to review or a meeting to prep.
---

Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# /pre-meeting-memo — write the memo before the meeting

Front-loads judgment: instead of confirming a founder's narrative in the room, you arrive testing your own hypotheses. Pairs with `company-analyst` / `market-researcher` for deep sizing.

**Read first:** the shared check list (skill `deal-screening-checklist`). It holds the severity tiers, sanity corridors, core checks, the deep-tech and health add-ons, the exit maths and the founder-call questions this memo uses. Tag every flag 🔴 / 🟡 / ⚪; hygiene (⚪) never enters the recommendation.

## When to run
- Before a founder / investor / partner meeting, given a deck, PDF, website, notes, or model.

## Output structure
0. **Short read** (top of the memo, readable alone) — three traffic-light lines (🔴 open dealbreakers · 🟡 to sharpen · 🟢 what holds), the tendency (*Deep dive* · *Wait for milestone X* with the date to look again · *Pass*), and the **top five founder questions**, one per biggest 🔴 flag. If `dealflow-intake` ran a fast screen, update it here rather than repeat it.
1. **Deal & meeting context** — who's in the room + when + the relationship; a **deal-terms box** (instrument · round size + how much already committed · valuation cap/pre-money · discount/entry price · resulting ownership + dilution path · milestones gating the next round · every earlier convertible with cap, discount, interest, maturity · option pool and whether it sits in the pre-money · liquidation preference, pro-rata, information rights · syndicate vehicle fees and carry; read the syndicate teaser for these first); and **"what they've already answered"** so you don't re-ask covered ground.
2. **Thesis** — the one-line bet, *yours* not theirs; **name the return shape** (venture power-law vs infra/operator/rollup) — it changes how to judge everything below. State the **why now** (the concrete trigger today; "artificial intelligence" alone is not one) and whether it holds.
3. **What would have to be true** — load-bearing conditions ranked by confidence × consequence; name the **barrier to belief** (the least-likely critical condition).
4. **Falsifying questions — categorized & sharp** (5–10), grouped e.g. *Financing/leverage · Unit economics & live actuals · Operations · Cap-table/structure · Framing/exit*. Each tied to a condition; phrase deal-specific, not generic.
5. **Independent number-verification plan** — never restate the founder's TAM/SAM/SOM or metrics; state how you'll verify each (top-down + bottom-up). Tag every figure: sourced-fact / inference / open-question. Run the **sanity corridors** of checklist §3 first (numbers agree across slides and model, lifetime value to acquisition cost, runway, growth path, step-up, use of funds, traction quality) and list each mismatch with its slide numbers.
6. **Model/deck quality tells** — artifact red flags that reveal rigor and become negotiating leverage: single-scenario / no sensitivity tab, unit-label errors (e.g. "TEUR" holding EUR), hardcoded drivers, "sensitivities fall out of the case" hand-waves, cash that goes thin, headline claims unbacked by live data.
7. **Premortem** — assume it failed 18 months on; ranked causal failure narratives → kill-criteria / tripwires.
8. **Recommendation** — proceed / pass / proceed-if / wait for milestone X + **the one test that decides it**; **exit maths** per checklist §7 (named buyers, multiple on the true revenue mix, bear/base/bull, net multiple on the ticket after dilution — does the base case already work, or only the moonshot?); **domain sparring** per checklist §9 (one to three people in your network with operating experience in this exact industry, with the reason); **sizing & portfolio-fit** (core vs passion/relationship ticket; size to the return shape + risk); and **how to play the meeting** (relationship dynamics, what NOT to commit, the specific outcome to walk away with).

## Challenge patterns (run against every deck; they feed §§3–5)
Distilled from live founder calls. Each is a test — phrased to the founder as a question, never a verdict:
- **Layer-on-top test** — map the fee/price against the customer's actual P&L: **which existing cost position does it delete?** A product that only saves the owner's *time* while deleting no budget line is a lifestyle product priced as a cost saver (rarely supports double-digit %-of-profit pricing). Challenge each claimed replacement line by line, including what the incumbent is *really* bought for (Doctolib = patient funnel, not booking functionality — replacing it means replacing function AND funnel).
- **Negative-selection-bias test** — subtract every non-buyer group from the claimed segment: those exiting another way, those who prefer employment, the DIY-capable who self-serve, and those too unaware to ever seek the product. The residual segment — not the gross count — is the market; make the deck's TAM survive that subtraction.
- **Trusted-advisor channel test** — ask "whom does this customer turn to for this decision today?" (bank, tax adviser, industry association, an independent financial adviser). Those incumbents are simultaneously distribution, gatekeeper, and lurking competitor; a GTM with no story for them has no entry, and their expansion roadmaps are competitive facts the deck omits.
- **Credential test** — check every founder title, "co-founder of", exit and exit-value claim against the commercial register, the acquirer's press release and the founders' own posts (exits often turn out to be subsidiaries, mergers or undisclosed terms). One overstated bio is noise; a pattern across the team is a candour signal. Raise it in the room as a question after the concessions, and judge the reaction, not the fact.
- **Comparator-fee test** — for franchise, licence or platform fees, find the nearest domestic system's fee and its partner count over time; a plan charging more than the comparator while growing faster than it needs a named reason.
- **Cold-start/trust test** — for holistic or franchise-like offerings sold to conservative buyers: what exactly makes customer #1–5 sign with a team that has no reference installations ("trust me bro" problem)? If the founder has no mechanism beyond the product's merits, market entry is the real risk regardless of TAM.
- **Checkmark-matrix test** — when the deck shows competition only as green ticks, search the web for the direct peers it leaves out (funding, founding year, headcount) and ask the three counter-questions of checklist §8: where are the strongest competitors better today, why have large customers chosen them so far, how much have the top three raised.
- **Low-tech-alternative test** — compute the customer's net return at full cost (subsidies and vouchers out; upkeep, training, integration, own staff time in) against the simplest low-tech way to solve the same problem, not against the most expensive competitor.
- **Add-on modules** — physical product, deep tech or university spin-off → checklist §5; any health deal → checklist §6 (regulatory route, who pays, clinical evidence, structure and professional code). Their 🔴 items join §4's questions.
- **Observed-vs-modelled test** — for every headline unit-economics claim (break-even month, payback, site margin), check whether it could have been observed given the operating age at the data cut; a "profitable from month 11" claim from a company that has run nine months is a model output. Also reconcile the EBITDA row with the use-of-funds slide: a gap equal to capital spending means a cash-flow line is labelled EBITDA. For self-pay medical services, divide the public price by the net price: a 1.19 ratio means VAT is charged, so ask who is legally the provider of the medical service.

## What it logs (to `deals/hypotheses.md`, marked proposed until you confirm)
- Each load-bearing external fact with its source and the date after which it needs re-checking.
- The central bet as a hypothesis: confidence (0–100%), predicted outcome with a date, review date.
- Any follow-up you own.

## After the meeting
A **diff checklist** against the call transcript or your notes: which conditions confirmed, which questions answered, what changed vs. the pre-meeting read.

## Rules
- Verify, don't restate. Separate fact / inference / open-question. One currency (€ default).
- **If a prior brief/notes exist on this deal, fold them in and reconcile** — don't duplicate or silently contradict; flag discrepancies (e.g. a round filling or terms changing between an older deck and the latest).
- Related-party structures (e.g. founders' own supplier/landlord) are dual-edged — name the moat *and* the governance flag.
- **Delivery in the room: concede the genuine good first (2–3 specifics, in writing), then land the flags as questions ("which cost line does this replace for the customer?") — it earns real concessions instead of defenses.** Bake this into how-to-play (§8).

Acceptance: opens with the short read (three traffic-light lines, tendency, top five founder questions); includes the deal-terms box + meeting context + what's-already-answered; why now; challenge patterns applied (layer-on-top · negative selection · trusted-advisor channel · cold-start · checkmark matrix · low-tech alternative), add-on modules where they fit; every flag tiered; sanity corridors run; categorized falsifying questions; independent verification (not restated); model/deck tells; premortem; exit maths with net multiple; domain sparring; sizing + how-to-play; hypothesis log; post-call diff.
