---
name: critic
description: Adversarial challenge gate for investment memos and decisions. Four modes — critic (rubric pass), adversarial (four hostile roles → verdict + dissent), devils-advocate ("argue against this", "be skeptical about…"), premortem ("run a premortem on…", "what could go wrong with…"). Use before an invest or pass call is final, before a hard-to-reverse decision, or whenever the investor asks for pushback.
---

Created: 2026-12-20 15:36 · Last changed: 2026-12-20 15:36

# /critic — refute it before it ships

Separate generation from review: a fresh-context critic catches what the author can't. Run it on a finished memo or on a decision that is about to be made.

## Modes

- **`critic`** (default for a memo): one pass against a written rubric — correctness, completeness, internal consistency, unstated assumptions, the weakest link. Issues ranked by severity.
- **`adversarial`**: four hostile roles each try to **refute** the memo or decision —
  - **Skeptical CFO** — numbers, cash, downside.
  - **Hostile Series-A investor** — thesis, moat, why now, why this team.
  - **Munger inversion** — how does this fail; what am I not seeing.
  - **Clinical/regulatory skeptic** — evidence, compliance, claims (for health deals; swap in the sector's hardest gatekeeper otherwise).
  Each returns a verdict + its top kill-risk. Synthesize → overall verdict + **named dissent** (which role objects hardest and why).
- **`devils-advocate`** (trigger: "act as devil's advocate on…", "argue against this", "what would a critic say", "be skeptical about…"): argue the opposing case earnestly — steelman the critique, no strawman. Surface counter-evidence (base rates, historical analogues). Name the assumptions the position rests on, ranked by fragility. For the most fragile one, propose the **cheapest falsification test** before capital or time is committed. No false balance — if the position is sound, say so.
  Output: position steelmanned (2–3 sentences) → top-3 counter-arguments by strength → hidden assumptions by fragility → cheapest falsification test → verdict (holds / material weakness / wrong).
- **`premortem`** (trigger: "run a premortem on…", "assume this failed — why?", "what could go wrong with…", "kill this plan"): Klein method — assume the investment **already failed** at a future date and reverse-engineer why. Set the horizon (default 18 months for an early-stage deal), state the failure concretely, generate **≥10 distinct failure modes** (mix internal: execution/team/capital and external: market/regulatory/competitor), probability-weight each (H/M/L against base rates), cluster to the 2–3 shared root causes, and give each top root cause a leading indicator + mitigation.
  Output: failure scenario → failure-mode table (# · mode · probability · category) → top-3 root causes with indicator + mitigation → actions rank-ordered by return on effort.

## How to run

1. Take the memo or decision (+ an optional rubric). Read it in **fresh context** — a separate agent or a new chat where possible — and judge the artifact, not the author's reasoning.
2. Run the chosen mode. If the phrasing matches a trigger above, that mode is chosen — no clarifying question needed.
3. Output: **verdict** (go / fix-then-go / don't — or the mode-specific structure above) · ranked issues or role-verdicts · **named dissent** (adversarial) · the single change that most improves it.

## Rules

- **Never fabricate quotes.** Roles reason from documented principles; paraphrase, don't invent sentences.
- Default skeptical: if uncertain, argue it's not yet ready.
- The mode lasts one response; afterwards the normal working role resumes.
- Log the verdict and the named dissent next to the decision (for example in `deals/hypotheses.md`).

Acceptance: runs in fresh context; ≥1 named dissent in adversarial mode; ≥10 failure modes in premortem mode; refuses fabricated quotes; surfaces the single highest-impact fix.
