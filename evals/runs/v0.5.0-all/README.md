# Test run v0.5.0, all 54 cases (December 9, 2026)

Every case in [`../../cases.jsonl`](../../cases.jsonl), the 46 older ones and the 8 added in 0.5.0, run on the final 0.5.0 text. This is the run that counts for 0.5.0.

- [`answers/`](answers/): all 216 answers, one file per case and setup.
- [`judgements/`](judgements/): the blind judge's scores. `letters` says which reply letter was which setup.
- [`summary.json`](summary.json): totals and per-case scores with the judge's one-line reason.

Answer model: Claude Sonnet via Claude Code. Judge: Claude Opus. Each case was answered once and nothing was re-run inside this folder. The earlier tries, and what changed after each one, are in [RESULTS.md](../../RESULTS.md#new-in-050).
