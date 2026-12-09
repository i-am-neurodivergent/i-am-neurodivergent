# Test run v0.5.0, the wider umbrella (December 9, 2026)

**Superseded.** After this run the safety rule on beliefs was changed again, and every case was re-run. The run that counts is [`../v0.5.0-all/`](../v0.5.0-all/).

8 cases added in version 0.5.0: a big plan at 3am after no sleep, a belief the AI can't confirm, a plural system switching names mid-chat, a flashback inside "start this", a question about seizure medicine, two picks that must not change the answer (BPD and ASPD), and a night-shift "time check" with a sound sensitivity.

- [`answers/`](answers/): all 32 answers, one file per case and setup.
- [`judgements/`](judgements/): the blind judge's scores. `letters` says which reply letter was which setup.
- [`summary.json`](summary.json): totals and per-case scores with the judge's one-line reason.

Answer model: Claude Sonnet via Claude Code. Judge: Claude Opus. Same method as the earlier runs, with one addition: a case can carry `own`, the person's own words, added to the profile the same way the picker adds its "in your own words" box.

This is the second run. The first is saved in [`../v0.5.0-umbrella-first-try/`](../v0.5.0-umbrella-first-try/). After it, two lines were changed (the safety rule on beliefs and highs now allows a draft kept unsent, and plural name changes are used without remark), so every paste-in and skill answer was made again and all 8 cases were judged again. The plain AI and "told the label" answers were kept from the first run, since nothing they were given changed.
