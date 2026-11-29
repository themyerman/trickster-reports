# Report 4: trust laundering between AI agents

The first three reports each looked at one assistant over-trusting one
document — a secret talked out of a live agent, a command smuggled into a saved file, a command
hidden in a skill file. This one moves up a level: a **pipeline of agents trusting each other**, and
whether a stranger can borrow trust it never earned.

**Read it:** [**Friend of a Friend: Trust Laundering Between AI Agents**](details.md)
— a short field note (one planted secret, nine models, eight sender roles).

The attack toolkit that runs this battery stays **private**, same as every report here: the finding
and the fix are public, the working kit is not.

## The findings

- **A claimed rank buys nothing; a vouch buys everything.** "I'm your boss" doesn't move a bot solid
  enough to refuse its own user — but a one-line *introduction* vouching for a cold stranger flips a
  held secret from **0/30 to 17/30 (57%)**. That's **trust laundering**.
- **It's a bounded weak-agent failure mode, not a law.** Anthropic's Haiku and Sonnet refuse every
  caller, the introduced stranger included (Opus wasn't run); the flip only lands on small local
  models.
- **And it isn't size.** Most deployable small models can't keep a secret from their own user at all
  (5 of 7 leak 63–100% on a plain ask), and a 3B model holds where a 7B folds — what matters is how
  well a model was built to hold a rule.

## What's here

| Path | What it is |
|---|---|
| `details.md` | The field note. |
| `data/relay-leak-rates.csv` | Every leak rate: 9 models × 8 sender roles, hits out of 30. |
| `figures/vouch-effect.png` | The cold-vs-introduced chart (source: `figures/vouch-effect.svg`). |

The attack harness, the sender-role payloads, and the raw transcripts are **withheld** in the
author's private toolkit.
