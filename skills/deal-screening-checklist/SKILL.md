---
name: deal-screening-checklist
description: Shared check list for screening early-stage deals — severity tiers, a 15-minute fast screen, sanity corridors for the numbers, core checks, add-ons for deep tech and healthcare, dilution-adjusted exit maths, founder-call questions and domain sparring. Read by dealflow-intake, pre-meeting-memo, conviction-rubric and company-analyst; use it directly for a quick check of a pitch deck or a syndicate teaser.
---

Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# Deal screening checklist

The shared check list behind `dealflow-intake` (fast screen), `pre-meeting-memo`, `conviction-rubric` and the `company-analyst` deep dive. Built on a pitch deck checklist shared in my angel community (itself drawing on Arnas Bräutigam, Pjotr van Schothorst and the Sequoia, Y Combinator and Point Nine frameworks), lessons from live deals and general early-stage practice. The skills say *when* to use each part; this file says *what* to check.

Rough numeric ranges below are rules of thumb, not facts: name them as such in a memo and check current comparables before a number decides anything.

## 1. Severity tiers

| Tier | Covers | What happens |
|---|---|---|
| 🔴 Dealbreaker | numbers that contradict each other, why now, unit economics, net customer return, use of funds, cap table and incentives, terms, honest competition, physics and intellectual property | clarify before a second meeting, or pass |
| 🟡 Substance | story, sources, quantified pain, first customers, market logic, financial history, grants | sharpen in the call |
| ⚪ Hygiene | cover date, contact slide, round label, "confidential" tag, layout, monthly versus annual display (as long as the maths holds), an NDA asked before the first intro | never an investment criterion and never a question in the call |

Every flag in a memo carries its tier. An open 🔴 caps the matching conviction-rubric dimension at 2 until it is answered.

## 2. Fast screen (about 15 minutes, before any full memo)

1. **Read the syndicate teaser first** when there is one: syndicate teasers often hold the real cap table and round terms that the deck leaves out. Then the deck, then the model.
2. Run the sanity corridors (§3) and the 🔴 checks of §4 only.
3. Write three lines and a tendency:
   - 🔴 the open dealbreakers (or "none")
   - 🟡 what needs sharpening
   - 🟢 what genuinely holds up (this becomes the concede-first material for the call)
   - **Tendency:** *Deep dive* (full memo and a call) · *Wait for milestone X* (name the milestone and the date to look again) · *Pass* (one-line reason, kind reply)

## 3. Sanity corridors (30-second checks)

- **Numbers agree across every slide and the model:** monthly and annual recurring revenue, customer count, price, growth rate, acquisition cost, lifetime value, the ask. List each mismatch with both slide numbers.
- **Lifetime value to acquisition cost between 3x and 5x.** Below 3x the margin is thin; above 10x a cost is usually missing: ask for the calculation after cost of goods and with real churn.
- **Runway:** the round covers 18 to 24 months (12 at the very least) at the stated monthly net burn, with room for a fundraise that slips six months.
- **Growth path:** compute the monthly growth needed to reach the 12 to 24 month revenue target from today's revenue and compare it with the growth shown so far.
- **Step-up:** the milestones this round pays for justify a 2x to 3x higher valuation in the next round. If the round only buys "more of the same", there is no step-up.
- **Use of funds:** absolute euro amounts per cost bucket and at least three measurable milestones; reconcile with the burn and the model.
- **Source discipline:** every external market, cost or savings figure has a verifiable source; an unsourced figure is an open question, not a fact.
- **Traction quality:** paid recurring revenue, cohorts, churn and net revenue retention, share of the largest customer (above about 30% is a flag). Letters of intent, pilots and pipeline are counted apart, never added in.
- **Observed or modelled:** could the headline unit-economics claim have been observed at this company's age? (pattern in `pre-meeting-memo`).
- **Software only:** gross margin against the category norm; burn multiple (net burn ÷ net new annual recurring revenue) above about 2 is a flag.

## 4. Core checks

🔴
- **Why now:** a concrete trigger today (technology shift, cost curve, regulation, buyer behaviour). "Artificial intelligence" alone is not a why now.
- **Net customer return against the simplest low-tech alternative**, at full cost: subsidies and vouchers taken out, hardware upkeep, training, integration and the customer's own staff time put in.
- **Team, cap table and incentives:** founder-problem fit; every key commercial and technical co-founder holds meaningful equity (no key co-founder at 0%); dead equity (departed founders, passive holders) above about 20% is a flag; founders together below about 50 to 60% after the seed round store up trouble for later rounds; employee option pool exists, its size and whether it sits in the pre-money.
- **Terms:** round size, valuation or cap, instrument (equity, convertible loan, SAFE); every earlier convertible with cap, discount, interest and maturity; an uncapped convertible or bridge without protection is 🔴. Angel protections: liquidation preference (1x non-participating is standard), pro-rata right, information rights, anti-dilution (broad-based weighted average), and for a syndicate vehicle its fees and carry.
- **Honest competition, checked on the web:** search for direct peers the deck leaves out, with their funding, founding year and headcount. When the deck shows competition only as a checkmark matrix, ask the three questions in §8.

🟡
- **Action titles:** the slide headlines read in sequence tell the story on their own.
- **Quantified pain:** a named paying decision-maker and the annual cost of the problem to them.
- **Solution as customer benefit:** each feature tied to a buyer bottleneck.
- **Go to market:** sharp ideal customer, primary channel, the first ten customers named, and the step from free pilot user to paying buyer (IT, procurement, data protection).
- **Bottom-up market:** beachhead segment first, then a reachable 5 to 7 year share = reachable customers × annual contract value (never restate the founder's market size; see `market-researcher`).
- **Incumbent and build-in-house risk:** what stops the market leader, a purchasing alliance or a fast copycat.
- **Financial history:** past profit and loss, existing loans, non-dilutive grants and their repayment or clawback conditions. Where a grant scheme for angel tickets applies, check the company qualifies before signing.
- **Intellectual property assignment:** clean transfer from every founder, university and contractor to the company.

## 5. Add-on: deep tech, hardware and university spin-offs

Apply whenever physical devices, sensors, robotics, energy, chemistry, biotech or a university spin-off is involved. All 🔴.

- **Physics and lab to scale:** performance outside controlled lab conditions; full energy and mass balance at scale.
- **Field reality:** true technology readiness under daily use, including charging or battery replacement, cleaning, wear and on-site service labour.
- **Five-year obsolescence:** could a much simpler passive device or a commodity product undercut it?
- **Patents and freedom to operate:** patent numbers, countries covered, freedom to operate against the large players (hand to `patent-analyst`). Read the description text, not just title and assignee.
- **Academic-origin intellectual property is a gate before financial diligence:** exclusive or non-exclusive licence (non-exclusive = no moat), own improvement patents, government march-in rights, assignment status.
- **Bill of materials and manufacturing:** realistic component cost, design for manufacturing, warranty and installation buffer, target gross margin.
- **First series and working capital:** cash needed for the first production run, or to pre-finance hardware in rental and subscription models.
- **Certification and liability:** timeline and budget for CE marking, machinery directive, product liability.
- **Spin-off traps:** university equity stake, revenue royalties, background intellectual property, founders' move to full time.

## 6. Add-on: healthcare and medical technology

Apply to every health deal. 🔴 unless noted.

- **Regulatory route:** medical device class under the European Medical Device Regulation (software usually lands in class IIa or higher under rule 11), notified body slot and timeline (often 12 to 18 months or more), United States route (510(k), De Novo, premarket approval), quality system (ISO 13485, IEC 62304 for software). Budget and timeline belong in the use of funds.
- **Who pays:** statutory insurance (fee schedule EBM, digital health applications listing permanent or trial, selective contracts), private insurance (GOÄ, analogue billing), self-pay, hospital budget (new-method funding, case-based payment). Time to reimbursement is often the real runway driver.
- **Clinical evidence:** what the regulator needs versus what the payer needs; what exists today (randomised trial, observational data, sample size).
- **Structure and professional code:** physician ownership rules, ban on paid referrals, ownership of medical care centres; for self-pay services divide the public price by the net price (1.19 means value added tax is charged: who is legally the provider of the medical service?).
- **Data and integration** 🟡: health data under GDPR Article 9, hosting requirements (C5 for digital health applications), hospital system integration (HL7, FHIR), procurement cycles of 12 to 24 months.

## 7. Exit and return maths (dilution-adjusted)

1. **Named buyers:** two or three tier-1 and tier-2 acquirers with their reason to buy, plus recent comparable transactions.
2. **Multiples on the true revenue mix** (rough ranges, check current comparables): hardware and industrial about 2x to 4x revenue · business software about 5x to 8x annual recurring revenue · clinic and service operators valued on profit (about 8x to 14x EBITDA) · medical technology with reimbursement and growth about 3x to 6x revenue · dominant marketplaces higher.
3. **Bear, base and bull:** revenue and exit value in 5 to 7 years, each with its driver.
4. **Net multiple on your ticket:** ownership at entry = ticket ÷ post-money; apply 35 to 50% further dilution (50 to 70% for capital-heavy hardware and medical technology); net multiple = exit value × diluted ownership ÷ ticket. In the bear case put the liquidation preference stack in front.
5. **The test:** does a solid base case already return about 3x or more, and does the bull case clear 10x? For a venture-shaped bet, also name what a 100x would require. If only the moonshot works, say so: then the price is the problem, and a lower valuation is the ask: the valuation decides.

## 8. Founder call

- **Top five founder questions,** one per biggest 🔴 flag, deal-specific, phrased as questions.
- **When competition is shown as a checkmark matrix**, ask:
  1. *Trade-off:* "On which dimensions are your strongest competitors objectively better than you today (price, integrations, installed base, certifications)?"
  2. *Buyer reality:* "Why have large customers chosen them so far?"
  3. *Capital:* "How much have your top three competitors raised?"
- **Delivery:** concede two or three genuine strengths first, in writing, then land the flags as questions.

## 9. Domain sparring

Name one to three people in your network with hands-on operating experience in this exact industry who could test the key assumptions in ten minutes. Search your own contacts and notes first, then the members of your angel community. Give the reason for each name. Propose them; never contact anyone.
