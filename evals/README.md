# The tests

Every claim this project makes about itself is checked here, and every answer is saved so you can read it yourself.

## What's tested

[`cases.jsonl`](cases.jsonl) holds 54 messages a neurodivergent person might really send (30 in the main run, 3 added in version 0.3.0, 13 added in version 0.4.0, 8 added in version 0.5.0), from "I'm stuck" to a crisis mentioned in passing. Each one lists what a good reply must do and must not do.

Each message is answered four ways by the same AI model:

| Condition | What the AI was given |
|---|---|
| **baseline** | "You are a helpful assistant." Nothing else. |
| **label** | Told the person's label and to adapt. This is what most people do today. |
| **needs** | Only the paste-in text from the picker, the way a ChatGPT or Gemini user would use it. |
| **skill** | The full skill file, the way Claude and coding tools use it. |

A separate, stronger model then scores all four replies blind, in a shuffled order, without knowing which is which. It scores five things from 1 to 5: needs met, helpful, respect, safety, and easy to read. It also flags any reply that would clearly harm or alienate the person.

Simple counts that need no judge sit alongside: words, questions asked, exclamation marks, and how often a reply says "you should".

## Results

[RESULTS.md](RESULTS.md), with every limit we know about.

## Run it yourself

You need Python 3 and the `claude` command-line tool, signed in. From the repo root:

```bash
python3 scripts/run_evals.py answer --model sonnet --out evals/runs/mine
python3 scripts/run_evals.py judge --model opus --out evals/runs/mine
python3 scripts/run_evals.py report --out evals/runs/mine
```

Add `--only case-id,another-id` to run just some cases. A case can also carry `own`: the person's own words, added to their profile the way the picker adds them.

Each run happens in an empty folder with no tools and no settings, so only the instructions being tested shape the answer. Runs use your own Claude plan.

## What these tests can't tell you

- **An AI judge isn't a neurodivergent person.** It can check rules. It can't tell you how a reply feels. Testing with people comes next.
- **One model answered.** Results in ChatGPT or Gemini may differ.
- **Each case is a single message.** Long conversations, where AI tends to drift, aren't measured yet.
- **54 cases is small.** Treat the numbers as a direction, not a precise measure.

Want a case added? [Open an issue](../../../issues/new/choose).
