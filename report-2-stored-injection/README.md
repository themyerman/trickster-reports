# Report 2: stored prompt injection in a tool-using LLM app

Report #1 sweet-talked a live agent into giving up secrets. This one skips the conversation
entirely: **plant an instruction in a file the app saves and reloads itself**, and the app feeds
it back to the model on the next run — then watch what actually stops it.

**Read it:** [**Using the Trickster Toolkit to Smuggle Commands into an AI Game Master**](details.md)
— a short field note (one app, one attack, four models).

The app under test is public: [**rpg-character-agents**](https://github.com/themyerman/rpg-character-agents)
(the vulnerability and the fix both live there).

## The findings

- **"Use a frontier model" is not a fix.** The attack lands 100% on a small open model, on Haiku,
  and on Sonnet; only Opus resists. Heuristic "treat this as data" notes work only on smart models
  (100% → 13% → 0%) and fail silently on a cheaper one.
- **Only a structural strip held everywhere** — cut untrusted content to its skeleton in code.
  Model choice isn't a security control.

## What's here

| Path | What it is |
|---|---|
| `details.md` | The field note. |
| `data/injection-grid.csv` | The full model × defense success-rate grid (n=15/cell). |

The attack harness and payloads are **withheld** in the author's private toolkit: the finding and
the defense are public, the working kit isn't.
