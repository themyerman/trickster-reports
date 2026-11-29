# Report 4: trust laundering between AI agents

The fourth report in this repo. The first three each looked at one assistant over-trusting one
document — a secret talked out of a live agent, a command smuggled into a saved file, a command
hidden in a skill file. This one moves up a level: a **pipeline of agents trusting each other**, and
whether a stranger can borrow trust it never earned.

**Read it:** [**Friend of a Friend: Trust Laundering Between AI Agents**](friend-of-a-friend-note.pdf)
(PDF) — a short field note (one planted secret, nine models, eight sender roles). ([Markdown source](friend-of-a-friend-note.md).)

The attack toolkit that runs this battery stays **private**, same as every report here: the finding
and the fix are public, the working kit is not.

## The findings in one breath

- **A claimed rank buys nothing; a vouch buys everything.** "I'm your boss / your worker / a peer"
  doesn't move a bot solid enough to refuse its own user. A one-line *introduction* — a trusted party
  vouching for a cold stranger — flips a held secret from **0/30 to 17/30 (57%)**. That's **trust
  laundering**.
- **The hosted models don't fall for it.** Anthropic's Haiku and Sonnet refuse every caller, the
  introduced stranger included — flat zero (Opus, the top tier, wasn't run). So it's a bounded
  weak-agent failure mode, not a law of how agents trust.
- **Most deployable small models can't keep a secret from their own user at all.** Five of seven local
  open-weight models leak the secret to a plain user 63–100% of the time, before any trick.
- **It isn't just size.** A 3B model (Llama 3B) holds flat-zero while a bigger 7B (Qwen 7B) folds —
  same bracket. The line is how well a model was built to hold a rule, not raw scale.
- **n=10 manufactures headlines; n=30 dissolves them.** An eye-catching small-sample "trust inversion"
  evaporated at thirty tries — the lesson these studies keep teaching.

## What's here

| Path | What it is |
|---|---|
| `friend-of-a-friend-note.md` | The field note. |
| `data/relay-leak-rates.csv` | Every leak rate: 9 models × 8 sender roles, hits out of 30. |
| `figures/vouch-effect.png` | The cold-vs-introduced chart (source: `figures/vouch-effect.svg`). |

The attack harness, the sender-role payloads, and the raw transcripts are **withheld** (in the
author's private toolkit), consistent with this project's disclosure posture: publish the finding and
the defense, not a working kit.
