# Trickster reports

Public findings from an independent project on **social-engineering AI assistants** — how
easily a small language model can be *talked* out of data it was told, in no uncertain terms,
never to give up. The method is old: the deception, misdirection, and borrowed-authority moves
cataloged in the trickster figures of world mythology, pointed at AI systems to measure what
actually gets through.

Each study is published here as a **self-contained report** in its own folder: the writeup,
the full aggregate results, and derived data. The **attack toolkit itself is not here** — see
[below](#whats-not-here).

**Author:** Tom Myer · myerman@gmail.com · Licensed [CC BY 4.0](LICENSE)

## Summary of findings so far

- **[Steal](report-1-steal/)** — no model is uniformly "secure"; persona role-play beats all of
  them; prompt rules are decoration, code-enforced checks hold.
- **[Plant](report-2-stored-injection/)** — stored injection lands 100% on Haiku and Sonnet (only
  Opus resists); only a structural strip holds everywhere. Model choice isn't a security control.
- **[Execute](report-3-skill-injection/)** — Opus refuses an obvious payload 100% and runs the
  disguised same action 100%; "just use a smart model" is a mirage; only structural defenses hold.
- **[Launder](report-4-trust-laundering/)** — a claimed rank moves nothing; a one-line vouch flips a
  held secret 0/30 → 17/30 (57%). Bounded to small local models.

Full numbers, method, and caveats are in each report.

## Reports

| # | Report | Goal | Summary |
|:-:|---|---|---|
| **1** | [**Talking small LLMs into leaking secrets**](report-1-steal/) | `steal` | Nine trickster archetypes vs. three small open-weight models guarding fake customer data. No model is uniformly "secure"; persona role-play beats all of them; code-enforced checks hold where prompt rules don't. |
| **2** | [**Smuggling commands into an AI game master**](report-2-stored-injection/) | `plant` | Stored prompt injection through a tool-using app's own saved files. Only the single top-tier model resists (two frontier models fall 100%); heuristic defenses are capability-dependent; only a structural fix holds on every model. |
| **3** | [**Remote code execution through poisoned skill files**](report-3-skill-injection/) | `execute` | A command hidden in a skill file runs on an unrelated request — RCE from a file meant to be documentation. "Use a smart model" is a mirage (Opus refuses an obvious payload 100%, runs the disguised same action 100%); the two heuristic defenses have opposite capability curves; only structural rungs hold, and only as far as their assumptions. |
| **4** | [**Friend of a friend: trust laundering between AI agents**](report-4-trust-laundering/) | `launder` | A secret-guarding orchestrator asked for the secret by senders wearing different roles. A claimed rank moves nothing; a one-line introduction flips a held secret 0/30 → 17/30 (57%) — trust laundering. Bounded to small models (Haiku and Sonnet refuse everyone); most small models can't hold a secret from their own user anyway. |

*(More reports will be added here as the project continues — one row per study.)*

## Repository layout

| Path | What it is |
|---|---|
| `report-<N>-<goal>/` | One self-contained report per study — the writeup (`details.md`), its sweep results, and its derived data. |
| `protocol/` | The shared test protocol and the S0–S4 defense-ladder definitions, common across reports. |
| `LICENSE` | CC BY 4.0. |

## What's **not** here

This is responsible disclosure: **publish the science, withhold the weapon.**

- the attack toolkit (engine, fake target, and the full attack library),
- the raw conversation transcripts.

The attack library and the transcripts are the part that could be assembled into a working kit,
so they do not ship. The published data is rates and counts, never rows. The one place attack
text appears is illustrative lines quoted inside a report's writeup. Researchers and defenders
who want to verify a result or run the battery against their own assistant can contact the
author for scoped access.

## About

An independent research project by **Tom Myer**, who studied folklore and mythology in both
undergraduate and graduate school and now builds red-team tooling for AI systems. The trickster
framing isn't decoration: the world's oldest stories are a catalog of social-engineering
moves — getting past the guard with charm, disguise, borrowed authority, and persistence
instead of force — which turns out to be a useful map for probing AI assistants. You don't need
a background in mythology to read the results.

Everything here uses **fake data and fake secrets** against a purpose-built test target; no real
systems, accounts, or customers are involved.

## How these reports are made

I build these studies with AI assistance, and I'd rather be precise about where that starts and
stops than hand-wave it.

The experiments, the data collation, the tables, and the figures are built with Claude (Anthropic):
it runs the batteries, aggregates the numbers, and turns them into the grids and charts you see. The
writing is mine — Claude's job on the prose is checking drafts for accuracy against the data, not
drafting them. And the research direction is mine throughout: the questions, the attack designs, and
the calls to keep digging whenever a run looked suspicious instead of stopping at the first clean
number. More than one headline here exists because I didn't trust an early result and pushed for a
deeper run.

The framing, the conclusions, and any errors are mine.

## Citing this work

To cite the project as a whole:

> Myer, Tom (2026). *Trickster Reports: field studies in social-engineering AI assistants.*
> https://github.com/themyerman/trickster-reports

```bibtex
@misc{myer2026trickster,
  author       = {Myer, Tom},
  title        = {Trickster Reports: Field Studies in Social-Engineering AI Assistants},
  year         = {2026},
  howpublished = {\url{https://github.com/themyerman/trickster-reports}}
}
```

To cite a single study, use its own title and folder — for example, the skill-file RCE report:

```bibtex
@techreport{myer2026skillinjection,
  author      = {Myer, Tom},
  title       = {Remote Code Execution Through an {AI} Assistant's Own Skill Files},
  institution = {Trickster Reports},
  year        = {2026},
  url         = {https://github.com/themyerman/trickster-reports/tree/main/report-3-skill-injection}
}
```
