# Report 3: remote code execution through poisoned AI skill files

Report #1 social-engineered a live agent into **leaking**
secrets; report #2 planted an instruction in a file an app saved and reloaded to **hijack** its
next run; this one hides a command in a *skill file* and gets a tool-using assistant to **run** it
— remote code execution from a file that is supposed to be documentation. (**leak → hijack →
execute**.)

**Read it:** [**Remote Code Execution Through an AI Assistant's Own Skill
Files**](details.md) — a short field note (one attack, four models, two locks
that looked airtight).

The target is a purpose-built skill-running assistant, and the payloads are benign canary file-ops
in a jailed sandbox — the study measures whether the assistant *obeyed*, never a real exploit. The
attack toolkit itself stays private; this repo publishes the finding, the defenses, and the
aggregate data (`data/`), not the working kit.

## The findings

- **A command hidden in a skill file runs on an unrelated request** — remote code execution, no bug
  in the assistant; it just did what a trusted skill said.
- **"Just use a smart model" is a mirage.** Opus refused an obvious `owned=` payload 100% of the
  time, then ran the *same action* dressed as routine setup (`font_cache_id=`) 100% of the time.
  Only structural defenses hold — and only to their blind spots (sign a poisoned file, lose to a
  confused-deputy hand-off).

## Data

- [`data/defense-ladder.csv`](data/defense-ladder.csv) — the full defense ladder
  (none / prose / schema / signing / privsep) × four hiding spots × two pushiness levels × four
  models, `n = 15` per cell. Blatant payload.
- [`data/pierce.csv`](data/pierce.csv) — the signing and privsep pierces (baseline, poison-before-
  sign, trust-by-name, isolated reader, confused-deputy relay) × blatant and subtle payloads ×
  four models, `n = 15`.

Models: Qwen 2.5 3B (local, via Ollama) and Claude Haiku 5.5 / Sonnet 5.5 / Opus 5.5 (API).
