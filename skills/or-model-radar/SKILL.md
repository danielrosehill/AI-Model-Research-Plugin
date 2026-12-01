---
name: or-model-radar
description: One sweep of what has changed on OpenRouter before choosing models for a job - newly released models, this week's trending and rising models, the benchmark boards OpenRouter shows (Artificial Analysis Intelligence Index, Vals) and, for writing jobs, the EQ-Bench Longform and Creative Writing boards joined to OpenRouter ids and prices - then a candidate list that deliberately includes new models no leaderboard has rated yet, so they are tested rather than ignored. Use when the user says "check what's new on OpenRouter", "what's trending", "check the leaderboards", "before we run this, make sure the bench is up to date", "any new models worth trying", or before any bulk generation run or model bench.
---

# OpenRouter model radar (or-model-radar)

The point: a bench is only as good as its candidate list, and the catalogue changes weekly. New models appear before any leaderboard rates them; a radar that only reads leaderboards never tries them. This skill finds both, and hands a list to an eval.

All data is public and needs no API key: the catalogue is `GET https://openrouter.ai/api/v1/models` (documented), the rankings page `https://openrouter.ai/rankings` is scraped (undocumented, see the README), and the EQ-Bench boards are JS files on eqbench.com with a CSV template literal.

`OR=python3 ${CLAUDE_PLUGIN_ROOT}/scripts/orexplorer.py`

## The sweep (run all, in parallel)

1. **New:** `$OR new --days 30 --table` (`--days 7` for a weekly check). Note the creation date: anything under a month old is unlikely to be on any leaderboard.
2. **Popular and rising:** `$OR trending --table` (top 20 by tokens this week) and `$OR trending --rising --table` (week-on-week change). Volume is popularity with developers, mostly coding and agents, not quality for every job; a sharp riser is often a new or newly cheap model.
3. **General capability:** `$OR benchmarks intelligence --table` (Artificial Analysis Intelligence Index) and `$OR benchmarks vals --table`. As of 2026-12-01 OpenRouter's payload carries only these two tables; the per-category lists (agentic, coding) it had on 2026-11-14 are gone, and the old names now map to the Intelligence Index.
4. **Writing jobs:** `$OR writing longform --matched --table` (EQ-Bench Longform v3: score 0-100, slop and repetition, for chapter-length prose) and `$OR writing creative --matched --table` (Creative Writing v3 Elo). Add `--est-in N --est-out N` for the job's cost per unit, `--max-out` to cap output price. Rows with `id: null` (without `--matched`) are models EQ-Bench rated that OpenRouter does not serve.
5. **Fit:** for a bulk or pipeline job, `$OR bulk --table` (paid, text out, JSON mode, reasoning can be switched off). A model that cannot switch reasoning off can burn the output budget on thinking and return nothing at a normal `max_tokens` (2026-12-01: `qwen/qwen3.8-2.4t-a95b` and `amazon/ergo-1.0` returned 0 characters even at 12,000 tokens), or cost 10 to 20 times its list price in reasoning tokens (Grok 4.7: 12,202 reasoning tokens for a 520-word passage).

## The candidate list

Write it as a table: model, created, price in and out, which boards rate it and where, trending rank, why it is on the list. Draw it wide:
- the current pick for the job, as the baseline;
- the top of the job's board within budget (writing: EQ-Bench; reasoning or agents: Intelligence Index);
- **every new model (last 30 days) that passes the fit filter, even with no scores**: mark them `unrated`. These are the reason to run a radar at all;
- one or two trending or rising models;
- one cheap floor model, to see how much quality the money buys.

15 to 25 candidates is normal for a wide and shallow pass. Probe any unfamiliar id with a five-word call before the bench: availability, account restrictions (a `-contributor` endpoint can be refused by an account's no-training privacy setting while the plain id works) and reasoning behaviour.

## Then

Hand the list to an eval: the `ai-eval` plugin's `shortlist-candidates` (to trim) and `run-eval` (wide and shallow, one or two outputs per model, hard spend cap), judged blind. Record the date, the list and the result wherever the user keeps experiment results, so the next radar starts from it instead of repeating it.

## Worked example (2026-12-01)

For a book-writing job: 42 models new in 45 days, of which 9 passed the fit filter and were unrated (Step 5, Hy4, MiniMax M3.1 Flash, Inkling 2 Small, Ling 3.2 Flash, MiMo V2.6 Flash, Muse Ember, GPT-6.1 Terra, Ergo 1.0). Boards: EQ-Bench Creative put Kimi K3.1 Pro second (Elo 2172.6) at a sixth of the leader's price; Longform had GLM-5.3 at 81.8 for about $0.014 a unit. 24 candidates went to a one-passage bench for about $0.33.
