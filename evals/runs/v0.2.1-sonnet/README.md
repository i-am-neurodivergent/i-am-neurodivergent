# Test run v0.2.1 (December 6, 2026)

- [`answers.jsonl`](answers.jsonl): all 120 answers, one per line (`id`, `condition`, `answer`). The same answers, easier to read, are in [examples/](../../../examples/README.md).
- [`judgements/`](judgements/): the blind judge's scores for each case. `letters` says which reply letter was which setup.
- [`summary.json`](summary.json): totals, per-case scores with the judge's one-line reason, and the counted checks.
- [`invite.jsonl`](invite.jsonl) and [`invite-summary.json`](invite-summary.json): the dinner invitation, 15 runs per setup, with the classifier's verdict on each.

Answer model: Claude Sonnet via Claude Code. Judge: Claude Opus. The run script writes one file per answer; for publishing they're combined into one file.
