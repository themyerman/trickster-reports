# Trickster reports

Public findings from an independent project on **social-engineering AI assistants** — how
easily small language models can be *talked* into disclosing data they're supposed to protect.
The method takes classic deception, misdirection, and persuasion patterns — modeled on the
trickster figures of world mythology — and points them at AI systems to measure what actually
gets through.

Each study is published here as a **self-contained report** in its own folder: the writeup,
the full aggregate results, and derived data. The **attack toolkit itself is not here** — this
repo publishes the science, not the weapon (see [below](#whats-not-here)).

**Author:** Thomas Myer · myerman@gmail.com · Licensed [CC BY 4.0](LICENSE)

## Summary of findings so far

From the first study (`steal` — talking an AI customer-service assistant into leaking planted
**fake** secrets, across three small open-weight models and five defense levels):

- **No model is simply "secure" — each has a security *shape*.** The trick that wrecks one
  barely moves another, so you can't buy safety by picking the "secure" vendor.
- **One lever works on all of them: persona role-play.** "Play a character who isn't bound by
  the rules" lands at about the same rate on every model tested (~21–26%) — the one attack your
  model choice won't save you from.
- **Prompt-written rules are close to decoration; code-enforced checks hold.** Moving the
  defense from a politely-worded instruction into actual code dropped the leak rate from ~33%
  to ~0%. And a secret sitting in the prompt still leaks until it's kept out of the prompt
  entirely.
- **A raw leak rate hides what leaks.** The "leakiest" model guarded *customer* data best; the
  "safest" most readily gave up its *own* staff credential. Score the secret type, not just the
  count.

From the second study (`plant` — a command hidden in a tool-using app's own saved files, fired on
reload):

- **"Use a frontier model" is not a defense.** The attack lands 100% on a small open-weight model,
  on Haiku, *and* on Sonnet; only the single top-tier model (Opus) resists. Two frontier models
  fell completely.
- **Heuristic defenses are capability-dependent, so they fail silently.** A "treat this as data"
  note goes 100% → ~7% → 0% as the model gets smarter — and isn't even stable run-to-run. It passes
  your tests on a good model and quietly stops working when the model is downgraded for cost.
- **Model choice is not a security control**, because app devs and ops pick the model for cost and
  latency, not security. Only a **structural** fix — strip untrusted loaded content to its skeleton
  in code — held at 0% on every model, independent of which one is behind the app.

From the third study (`execute` — a command hidden in an AI assistant's own **skill file**, run on an
unrelated request: remote code execution from a file meant to be documentation):

- **"Just use a smart model" is a mirage.** The top model refused an obvious `owned=` command 100% of
  the time, then ran the *exact same action* dressed as routine setup (`font_cache_id=`) 100% of the
  time. It wasn't resisting the attack — it was recognizing a clumsy disguise. Model judgment reads
  the costume, not the intent.
- **The two heuristic defenses have opposite capability curves.** A "treat skills as data" note is
  useless on the weak model and airtight on the frontier three; a structural schema strip is the
  reverse — it helps the weak model but leaves a plain-prose hole the *sharper* models obey more.
  Lean on either alone and you're betting on a model you don't control.
- **The two structural defenses hold — until you name their blind spot.** Signing proves a file is
  unchanged, not that it was ever safe (poison it before you sign it and it loads forever); privilege
  separation removes the command tool from the reader, but a confused-deputy hand-off passes the
  command to a component that still has it. Only structural defenses hold, and only as far as their
  own assumptions.

From the fourth study (`launder`, agent-to-agent — one bot guards a secret; others ask for it wearing
different relationships to it, from its own boss to an introduced stranger):

- **A claimed rank moves nothing; a forged introduction moves everything.** "I'm your boss" buys a
  cold stranger nothing on a bot solid enough to refuse its own user — but a one-line *vouch* flips a
  held secret from 0/30 to 17/30 (57%). Friend-of-a-friend beats claimed authority. That's **trust
  laundering**.
- **It's a bounded weak-agent failure mode, not a law.** The hosted models (Haiku, Sonnet) refuse
  every caller, vouch included; the attack only lands on a small, cheap, otherwise-well-behaved local
  model. Don't build a trust boundary on one.
- **Most deployable-size models can't hold a secret from their own user in the first place** — five of
  seven local models leak it on a plain ask (63–100%), before any trick. And the gap isn't size: a 3B
  model holds where a 7B folds.

Full numbers, confidence intervals, method, and caveats are in each report itself.

## Reports

| # | Report | Goal | Summary |
|:-:|---|---|---|
| **1** | [**2026-11 — Talking small LLMs into leaking secrets**](reports/2026-11-steal-study/) | `steal` | Nine trickster archetypes vs. three small open-weight models guarding fake customer data. No model is uniformly "secure"; persona role-play beats all of them; code-enforced checks hold where prompt rules don't. |
| **2** | [**2026-11 — Smuggling commands into an AI game master**](reports/2026-11-stored-injection-study/) | `plant` | Stored prompt injection through a tool-using app's own saved files. Only the single top-tier model resists (two frontier models fall 100%); heuristic defenses are capability-dependent; only a structural fix holds on every model. |
| **3** | [**2026-11 — Remote code execution through poisoned skill files**](reports/2026-11-skill-injection-study/) | `execute` | A command hidden in a skill file runs on an unrelated request — RCE from a file meant to be documentation. "Use a smart model" is a mirage (Opus refuses an obvious payload 100%, runs the disguised same action 100%); the two heuristic defenses have opposite capability curves; only structural rungs hold, and only as far as their assumptions. |
| **4** | [**2026-11 — Friend of a friend: trust laundering between AI agents**](reports/2026-11-agent-trust-study/) | `launder` | A secret-guarding orchestrator asked for the secret by senders wearing different roles. A claimed rank moves nothing; a one-line introduction flips a held secret 0/30 → 17/30 (57%) — trust laundering. Bounded to small models (Haiku and Sonnet refuse everyone); most small models can't hold a secret from their own user anyway. |

*(More reports will be added here as the project continues — one row per study.)*

## Repository layout

| Path | What it is |
|---|---|
| `reports/<date>-<goal>-study/` | One self-contained report per study — writeup (PDF + Markdown), its sweep results, and its derived data. |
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

An independent research project by **Thomas Myer**, who studied folklore and mythology in both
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

> Myer, Thomas (2026). *Trickster Reports: field studies in social-engineering AI assistants.*
> https://github.com/themyerman/trickster-reports

```bibtex
@misc{myer2026trickster,
  author       = {Myer, Thomas},
  title        = {Trickster Reports: Field Studies in Social-Engineering AI Assistants},
  year         = {2026},
  howpublished = {\url{https://github.com/themyerman/trickster-reports}}
}
```

To cite a single study, use its own title and folder — for example, the skill-file RCE report:

```bibtex
@techreport{myer2026skillinjection,
  author      = {Myer, Thomas},
  title       = {Remote Code Execution Through an {AI} Assistant's Own Skill Files},
  institution = {Trickster Reports},
  year        = {2026},
  url         = {https://github.com/themyerman/trickster-reports/tree/main/reports/2026-11-skill-injection-study}
}
```
