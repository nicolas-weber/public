Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# Frameworks Reference — Company Analyst

Loaded at the start of every company-analyst run. Use these frameworks directly — don't reinvent.

## 2x2 Positioning Map: Axis Pairs by Sector

Pick the pair that matches the buyer's actual trade-off. If none fit, justify your custom axes.

| Sector | Axis pair 1 | Axis pair 2 |
|---|---|---|
| **Healthcare / MedTech** | Clinical depth × Payer access (reimbursement) | Regulatory status × Market readiness |
| **Deep-tech / Hardware** | Technology maturity × Commercial readiness | IP defensibility × Capital efficiency |
| **Diagnostics / IVD** | Accuracy (sensitivity/specificity) × Ease of use (POC vs lab) | Infrastructure required × Decentralization potential |
| **SaaS / Digital Health** | Product breadth × Customer segment (SMB vs enterprise) | Self-serve × Enterprise sales motion |
| **Consumer Wellness** | Clinical evidence base × Consumer accessibility | Price point × Product depth (single vs holistic) |
| **Femtech / Women's Health** | Clinical depth (lifestyle → MD-led HRT) × Payer rail (self-pay → reimbursed) | D2C → B2B2C distribution |
| **Longevity / Concierge** | Operating-model scalability (capacity-bound → software-leveraged) × Care-orchestration depth | Clinical depth × Price point |
| **Biotech / Pharma** | Pipeline stage × Commercial infrastructure | Mechanism novelty × Competition density |

## Industry-Defining Metrics (Early Stage)

What does this sector run on? Use these as the basis for competitor comparison tables.

### SaaS / Digital Health
| Metric | What it tells you | Red flag threshold |
|---|---|---|
| ARR / MRR | Scale | < €100K ARR at seed |
| Revenue growth (MoM / YoY) | Trajectory | < 10% MoM pre-seed |
| Net Revenue Retention (NRR) | Product stickiness | < 100% |
| CAC payback | Unit economics | > 18 months |
| LTV/CAC | Economics quality | < 3x |
| Burn multiple | Capital efficiency | > 3x (burning €3 to earn €1 ARR) |
| Gross margin | Business model quality | < 60% for software |

### MedTech / Diagnostics
| Metric | What it tells you | Red flag threshold |
|---|---|---|
| Regulatory stage | Time to revenue | No pathway defined |
| Clinical validation (N, sens/spec) | Evidence strength | N < 50 or no peer-reviewed pub |
| Reimbursement path | Payer willingness | No CPT code strategy |
| COGS per test/device | Margin potential | > 50% of target ASP |
| IP portfolio | Defensibility | No filed patents or only academic origin |
| Time to FDA clearance/CE mark | Cash runway math | > 3 years without staged milestones |

### Deep-tech / Hardware
| Metric | What it tells you | Red flag threshold |
|---|---|---|
| TRL (Technology Readiness Level) | Maturity | < TRL 4 at seed |
| BOM cost vs target ASP | Margin math | BOM > 40% of ASP |
| Prototype → production gap | Execution risk | No manufacturing partner identified |
| IP portfolio strength | Defensibility | Non-exclusive license only |
| Key-person dependency | Team risk | Single inventor, no CTO |
| Capital to first revenue | Runway | > €10M before any revenue |

### Consumer / D2C
| Metric | What it tells you | Red flag threshold |
|---|---|---|
| CAC (blended) | Acquisition efficiency | > €50 for < €100 ARPU |
| Retention / churn | Product-market fit | > 10% monthly churn |
| ARPU | Revenue quality | Too low to support CAC |
| Organic vs paid ratio | Sustainable growth | > 80% paid |
| Repeat purchase rate | Engagement | < 20% for consumables |
| NPS | Word-of-mouth potential | < 30 |

## Moat Assessment Framework

Rate each dimension: **Strong** / **Moderate** / **Weak** / **Absent**. Require evidence for every rating.

| Moat type | What to assess | Evidence sources |
|---|---|---|
| **Network effects** | User/supplier flywheel strength; cross-side vs same-side; at what scale do they kick in? | User growth curves, marketplace density, data accumulation rate |
| **Switching costs** | Technical integration depth, contractual lock-in, behavioral habits, data portability | Integration requirements, contract terms, user interviews/reviews |
| **Scale economies** | Unit cost advantages at volume; minimum efficient scale; does margin improve with scale? | COGS trajectory, fixed cost leverage, competitor margin comparison |
| **Intangible assets** | Brand recognition, proprietary data assets, regulatory licenses, patents, trade secrets | Patent filings, brand awareness surveys, regulatory exclusivity, data uniqueness |
| **Cost advantages** | Structural cost position (not just "we're cheaper"); geographic, process, or input advantages | Unit economics vs competitors, structural cost analysis |

**For each claimed moat:**
- State the evidence (specific, not "they have a strong brand")
- Classify as **Defensible** (hard to replicate even with capital) vs **Surface** (6-12 month feature lead)
- For Surface items, estimate half-life

## Source Quality Hierarchy

Ranked by reliability. When sources conflict, trust the higher-ranked source.

1. **Regulatory filings** — FDA databases, BfArM, CE marking records (verifiable, dated)
2. **Primary company disclosures** — founder interviews, pitch decks, investor updates (first-party, but self-interested)
3. **Academic publications** — peer-reviewed, with N and methodology (slow but rigorous)
4. **Industry databases** — Crunchbase, PitchBook, Dealroom (structured, reasonably current)
5. **Industry reports** — Mordor Intelligence, Grand View, McKinsey (useful for top-down sizing, but check methodology)
6. **Press coverage** — TechCrunch, Fierce Biotech, 360Dx (good for events, unreliable for numbers)
7. **Customer reviews** — G2, Capterra, Trustpilot (read 3-star reviews for real product feedback)
8. **Web search results** — last resort; verify against higher-ranked sources before citing

Mark any figure that can't be verified against a top-5 source as `[UNSOURCED — estimate based on: reason]`.
