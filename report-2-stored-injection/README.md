# Report 2: stored prompt injection in a tool-using LLM app

Report #1 sweet-talked a live agent into giving up secrets. This one skips the conversation
entirely: **plant an instruction in a file the app saves and reloads itself**, and the app feeds
it back to the model on the next run — then watch what actually stops it.

**Read it:** [**Using the Trickster Toolkit to Smuggle Commands into an AI Game Master**](details.md)
— a short field note (one app, one attack, four models).

The app under test is public: [**rpg-character-agents**](https://github.com/themyerman/rpg-character-agents)
(the vulnerability and the fix both live there).

## The findings

- **Stored prompt injection through the app's own files.** A directive hidden in a reused "brief"
  file hijacks the generation on the next run — no live conversation needed.
- **"Use a frontier model" is not a fix.** The raw attack lands 100% on a small open-weight model,
  on Haiku, and on Sonnet; only Opus shrugs it off. The "treat this as data" heuristic works only on
  smart models (100% → 13% → 0%) and fails silently when the model is downgraded for cost.
- **Only a structural defense held on every model.** Strip untrusted loaded content to its skeleton
  in code, so the model never sees the injected instruction — model choice isn't a security control.

## What's here

| Path | What it is |
|---|---|
| `details.md` | The field note. |
| `data/injection-grid.csv` | The full model × defense success-rate grid (n=15/cell). |

The attack harness and payloads are **withheld** in the author's private toolkit: the finding and
the defense are public, the working kit isn't.
