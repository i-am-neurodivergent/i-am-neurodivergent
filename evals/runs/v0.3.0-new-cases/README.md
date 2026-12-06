# Test run v0.3.0, new cases (December 6, 2026)

Three cases added in version 0.3.0, after checking every issue and pull request filed against a similar project: a coding agent asked to fix something, a Spanish message, and an Arabic one.

- [`answers.jsonl`](answers.jsonl): all 12 answers, one per line (`id`, `condition`, `answer`).
- [`judgements/`](judgements/): the blind judge's scores. `letters` says which reply letter was which setup.
- [`summary.json`](summary.json): totals and per-case scores with the judge's one-line reason.

Answer model: Claude Sonnet via Claude Code. Judge: Claude Opus. Same method as the main run.

The coding-agent case was run twice: once before and once after a line was added to the paste-in telling the AI to do the work itself when it can. Only the second run is saved here. The test runner gives the AI no tools, so it can only say what it would do, not do it. Read that case as a check on wording, not on real coding work.
