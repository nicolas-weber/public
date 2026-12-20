<!-- Created: 2026-12-20 15:52 · Last changed: 2026-12-20 15:52 -->

# Skills

Skills for Claude that I use in my own work. Each folder holds one skill as a `SKILL.md` file; copy the folders you want into `~/.claude/skills/`.

## Deal analysis

Ten skills for screening early-stage deals and analysing companies, from a 15-minute check of a pitch deck to a full investment memo.

```mermaid
flowchart TD
    A["A new deal arrives<br/>deck, syndicate teaser, model, mail"] --> B["dealflow-intake<br/>files sources, runs the fast screen"]
    B -- "open dealbreaker" --> X["Pass or wait for a milestone"]
    B -- "screen says deep dive" --> C["pre-meeting-memo<br/>thesis, falsifying questions, premortem"]
    C --> D["conviction-rubric<br/>score 1 to 4, names the diligence focus"]
    D -- "score below 3" --> Y["Decide after the founder call"]
    D -- "score 3 or more, or a large ticket" --> E
    subgraph E["company-analyst: deep dive, findings cross-checked"]
        direction LR
        E1["market-researcher"]
        E2["competitive-analyst"]
        E3["patent-analyst"]
        E4["strategy-consultant"]
    end
    E --> F["critic<br/>argues against the finished memo"]
    F --> G["Decision: invest, pass or wait"]
```

Every step reads the shared check list in `deal-screening-checklist`.

| Skill | What it does | Use it when |
|---|---|---|
| [`dealflow-intake`](dealflow-intake/SKILL.md) | Front door: files the sources, checks for prior context, runs the fast screen, then calls the memo and the score | A new deck, teaser or deal mail arrives |
| [`deal-screening-checklist`](deal-screening-checklist/SKILL.md) | The shared check list: severity of each flag, checks on the numbers, add-ons for deep tech and healthcare, exit maths | The other skills read it; alone, for a 15-minute screen of a deck |
| [`pre-meeting-memo`](pre-meeting-memo/SKILL.md) | A memo with your own thesis, the questions that could falsify it, a plan to verify the numbers and a premortem | Before a founder call |
| [`conviction-rubric`](conviction-rubric/SKILL.md) | A score from 1 to 4 on team, product, market, execution and fundraisability; names the focus for diligence | After the memo, and again after the call |
| [`company-analyst`](company-analyst/SKILL.md) | The deep dive: runs the four research skills side by side, checks their findings against each other, writes the investment memo | The score is 3 or more, or the ticket is large |
| [`market-researcher`](market-researcher/SKILL.md) | Independent market sizing, top-down and bottom-up | Market size is the open question |
| [`competitive-analyst`](competitive-analyst/SKILL.md) | Capability matrix, positioning map, real moat versus short-lived lead | Competition is the open question |
| [`patent-analyst`](patent-analyst/SKILL.md) | Prior art, freedom to operate, open territory | Deep tech and hardware |
| [`strategy-consultant`](strategy-consultant/SKILL.md) | A one-page scorecard: strategy, or only a plan | Judging the leadership |
| [`critic`](critic/SKILL.md) | Argues against the finished memo: rubric check, four hostile roles, devil's advocate, premortem | Before the decision is final |

### Make them yours

- **Your principles.** `company-analyst` ends with a list of investment principles and gives each one a verdict in every memo. Replace the list with your own.
- **Your folders.** The skills file everything under a `deals/` folder: sources, memos, a register of all deals and a log of hypotheses to review. Change the paths to match your setup.
- **Your field.** Section 6 of the checklist is written for healthcare in Germany. Add a section for the sector you know best.
- **Rules of thumb.** The numeric ranges in the checklist (exit multiples, dilution, runway) are rough guides. Check current comparables before a number decides anything.
- **Let them learn.** After each deal, tell Claude what the memo missed and ask it to update the skill.

To try one with no set-up at all, attach a pitch deck to a chat, paste the text of the checklist and ask: "Screen this deck with the checklist."

### Credits and limits

- The check list builds on a pitch deck checklist shared in my angel community, which draws on Arnas Bräutigam, Pjotr van Schothorst and the Sequoia, Y Combinator and Point Nine frameworks.
- The strategy frameworks are curated from Eric Partaker's "Strategy Book in One Page" (2025).
- These skills give an analyst's read. They are not investment advice, and the decision stays with the investor.
