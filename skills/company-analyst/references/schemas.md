Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# Schemas Reference — Company Analyst

Reusable table templates for investment memos. Copy these structures directly — don't reinvent formats each run.

## Market Sizing — Top-Down Layers

~~~
| Layer | Figure | Source / Logic |
|---|---|---|
| Global [category] market [year] | $X B | [Named report, year] |
| [Geography] share (~X% of global) | $X M | [Logic for the split — GDP-weighted, population-weighted, or direct source] |
| [Relevant sub-segment] | $X M | [Why this slice — product form, buyer type, use case] |
| Digital / POC / software layer (if different from above) | $X M | [Distinguish if applicable — drug market ≠ service market] |
~~~

## Market Sizing — Bottom-Up Build

~~~
| Driver | Value | Source |
|---|---|---|
| [Target population, geography] | X M | [Destatis / Eurostat / Census / WHO] |
| × [incidence or prevalence rate] | X% | [Peer-reviewed literature, named study] |
| = [Addressable cohort] | X M | |
| × [% moderate-to-severe / treatment-relevant] | X% | [Named study or industry benchmark] |
| = [Treatment-relevant cohort] | X M | |
| × [ARPU / willingness to pay] | €X/yr | [Benchmark: named comparable product at named price] |
| = **TAM** | **€X M** | |
~~~

## Market Sizing — Reconciliation

Always state when top-down and bottom-up disagree:
~~~
Top-down (€X M [scope]) vs. bottom-up (€Y M [scope]) differ because [reason].
[If >2x disagreement: which one is wrong and why.]
~~~

## Market Sizing — SOM Year-by-Year

~~~
| Year | Assumption | Revenue range |
|---|---|---|
| Y1 ([year]) | [specific milestones: X partners, Y users, Z regulatory events] | €X-Y M |
| Y2 ([year]) | [expansion: new channels, geographies, products] | €X-Y M |
| Y3 ([year]) | [scale: market share %, comparable trajectory reference] | €X-Y M |
~~~

Year-3 SOM = X-Y% of SAM, consistent with [named comparable company] at equivalent stage.

## Feature & Capability Matrix

~~~
Scoring: ● = full / ◐ = partial / ○ = absent / — = unknown

| Capability | Subject | Comp A | Comp B | Comp C | Comp D | Do Nothing |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| [Buyer criterion 1] | ● | ◐ | ○ | ● | ○ | ○ |
| [Buyer criterion 2] | ◐ | ● | ● | ○ | ◐ | ● |
| [Buyer criterion 3] | ● | ● | ◐ | ◐ | ○ | ○ |
| ... | | | | | | |
| **[Moat dimension 1]** | **●** | ○ | ◐ | ○ | ○ | ○ |
| **[Moat dimension 2]** | ◐ | ○ | ○ | **●** | ○ | ○ |
~~~

**Always include** "Do Nothing" / status quo as a column. Below the matrix, add a one-line read: "Read: [what this pattern means for the investment decision]."

## Pricing Comparison Table

~~~
| Provider | List price | Reimbursed via | Effective cost to buyer | Model |
|---|---|---|---|---|
| **Subject** | €X/mo or €X one-time | [Payer name, %] | €X | [Subscription / per-test / one-time] |
| Comp A | €X | [Self-pay / insurance / employer] | €X | [Model] |
| Comp B | €X | [Channel] | €X | [Model] |
| Do Nothing | €0 or [existing cost] | — | [Real cost of status quo] | — |
~~~

Below: "Read: [what pricing pattern means — is the subject competitive, premium, or locked out?]"

## Competitor Deep-Card

Two tables per competitor (top 3-5 competitors):

**Metrics:**
~~~
| Metric | Value |
|---|---|
| Founded | [Year] |
| HQ | [City, Country] |
| Funding | [Total raised], [last round type + amount + date] |
| Team size | [N employees, growth signal] |
| Revenue / traction | [If known — users, ARR, customers] |
| Regulatory status | [FDA stage / CE mark / DiGA / none] |
| Key investors | [Named, especially strategic] |
~~~

**Qualitative:**
~~~
| Category | Assessment |
|---|---|
| What they do | [1 sentence] |
| Strengths | [2-3 bullets with evidence] |
| Weaknesses | [2-3 bullets — be uncomfortable] |
| Strategy | [Current direction, recent moves] |
| Threat to subject | [High / Medium / Low — why] |
~~~

## Positioning Map (ASCII)

~~~
                        [AXIS Y HIGH LABEL]
                              ▲
                              │
           Player A ●         │         ● Subject
                              │
           Player B ●         │         ● Player C
                              │
[AXIS X LOW] ─────────────────┼───────────────── [AXIS X HIGH]
                              │
                              │         ● Player D
           Player E ●         │
                              │
                              ▼
                        [AXIS Y LOW LABEL]
~~~

Above the map: state axis choices and why ("Two axes that match buyer decision logic:"). Below the map: name the empty quadrants and explain why they're empty.

## Adjacent / Indirect Competitors

~~~
| Company | Angle | Threat level | Why |
|---|---|---|---|
| [Name] | [How they could enter] | High / Medium / Low | [One-line justification] |
~~~

## Future Entrants (12-24 month horizon)

~~~
| Threat | Probability | Why | What they'd bring |
|---|---|---|---|
| [Company or category] | High / Medium / Low | [Trigger for entry] | [Capabilities that matter] |
~~~

## Risk & Kill Criteria

~~~
| Risk | Probability | Impact | What would make me walk away |
|---|---|---|---|
| [Named risk] | High / Medium / Low | Critical / High / Medium | [Specific, falsifiable condition] |
~~~

## Strategic Options Matrix

~~~
| Strategy | Capital required | Time to scale | Defensibility | Recommendation |
|---|---|---|---|---|
| A. [Current path] | [€X M] | [X-Y years] | [assessment] | [Recommend / Avoid / Conditional] |
| B. [Alternative] | [€X M] | [X-Y years] | [assessment] | [Recommendation + rationale] |
~~~

## Scenario Analysis (Bull / Base / Bear)

~~~
| Scenario | Probability | Key driver | Implication for investment |
|---|---|---|---|
| Bull | X% | [Specific, quantified trigger] | [What happens to value] |
| Base | X% | [Current trajectory] | [Expected outcome] |
| Bear | X% | [Specific risk materializing] | [Downside + whether it's fatal] |
~~~

## Moat Assessment Summary

~~~
| Moat type | Rating | Evidence | Defensible or Surface? |
|---|---|---|---|
| Network effects | Strong / Moderate / Weak / Absent | [Specific evidence] | [D/S + half-life if Surface] |
| Switching costs | [Rating] | [Evidence] | [D/S] |
| Scale economies | [Rating] | [Evidence] | [D/S] |
| Intangible assets | [Rating] | [Evidence] | [D/S] |
| Cost advantages | [Rating] | [Evidence] | [D/S] |
~~~

## Methodology & Limitations

~~~
**Methodology:** [What you checked, how, when.]
**Limitations:**
- [What you couldn't verify — be specific]
- [What might be stale — time sensitivity]
- [What was estimated vs sourced]

**Confidence by section:**
| Section | Confidence | Why |
|---|---|---|
| Market sizing | [High / Medium / Low] | [Justification] |
| Competitive mapping | [H/M/L] | [Justification] |
| Team assessment | [H/M/L] | [Justification] |
| IP / technology | [H/M/L] | [Justification] |
~~~
