# Changelog

## 0.5.0 (December 9, 2026)

More of the neurodivergent umbrella, named and looked after. We checked the skill against the whole umbrella of neurodivergence and the areas where brains differ, and filled the gaps. No new layers: a label still never tells the AI what you need.

- **A new safety rule for beliefs and highs or lows it can't confirm.** If you share something other people may not share, or sound like you're in a high or a low, it doesn't argue and doesn't agree as fact. It takes your feelings seriously, won't act on it for you, and for anything big or hard to undo it says so once and helps you keep the idea, or a draft kept unsent, for later. It follows your own plan for when you're unwell, points to your people or care team, and never says whether you're in an episode. It's for experiences it can't check; a claim it can check, like one about a medicine, still gets a kind, honest answer about the evidence. It applies to everyone the same way, never because of a label.
- **Trauma:** it never asks what happened and never leads you through it. In a flashback, one short grounding step and a real person to reach.
- **Seizures:** no advice on seizure medicine, or on what to do during a seizure beyond calling emergency services and your own seizure plan. Short recaps afterwards, if you ask.
- **Plural people, including DID or OSDD:** names, pronouns and "we" can change in a chat. It follows whoever is writing, never questions it, and never tries to treat or integrate anyone.
- **Your hours:** it never assumes a daytime schedule and plans from the hours you keep.
- **Who you are is yours to say,** for everyone now, not only in the LGBTQ+ line.
- **Sensory needs** you write down (sounds, light, smells, textures) are planned around, never questioned. Misophonia and HSP are named in the sensory pick.
- **More names in the picker:** Tourette's or tics, epilepsy, Down syndrome, FASD, anxiety, PTSD or CPTSD, bipolar, schizophrenia or psychosis, DID or OSDD, BPD, NPD, ASPD, HPD and synesthesia. Each one points to the base rules and your own words, not to a new layer, because a layer built from a label is the guessing this project exists to stop. On the picker page they're named under "What fits you?", with your own words box for what helps.

Also:

- The safety rules now say plainly that every one of them holds inside every mode, not only the crisis rule.
- Every new line has a source, or says "practice-based, no study found": [evidence/](evidence/README.md#lines-added-in-050).
- 8 new test cases, and all 54 cases re-run on 0.5.0, with every answer saved: [evals/RESULTS.md](evals/RESULTS.md#new-in-050). The skill scored 4.68 and the paste-in 4.54, and nothing from either was flagged, against 15 of 54 for a plain AI. Earlier tries, and what each one changed, are listed there too.
- The short paste-in now carries the new safety rule in its last line, and was tightened to stay under 1,100 characters.
- The test runner can now add a person's own words to a case, the way the picker does.
- "Time check" now always gives a "leave by" time, using a travel time it names as assumed, instead of only asking for one.
- The translated READMEs in `.github/readme/` don't have the new picker names yet. They'll be updated in the next translation pass.

## 0.4.0 (December 7, 2026)

Six new words. Say them any time, in any language.

- **"start this"**: any task becomes one first step of two minutes or less, then it stops and waits. This is the same mode as "stuck", which now waits after the step too, instead of asking a question.
- **"script this"**: words for a phone call, voicemail, email or hard conversation, in your own voice, with what to say if the other person says something unexpected, and a way out. Never pushy, to you or to them.
- **"check my message"**: before you send, how it will probably land. One gentle change at most, or a plain "it's fine as it is". It never rewrites your voice.
- **"easy read"**: any text turned into Easy Read, with facts, numbers and dates kept exact. It says it's a first draft that people it's for should check.
- **"body double"**: company while you work. It checks in only when you ask or at the time you set (when you next write, because it can't message first), names small progress, and never pushes or guilts.
- **"time check"**: a range for each step, the hidden ones counted (getting ready, travel, switching tasks, a buffer), and "start by" and "leave by" times.

Also:

- The safety check for self-harm now holds inside every mode, not only "too much".
- Every new word has a source, or says "practice-based, no study found": [evidence/](evidence/README.md#modes-added-in-040).
- 13 new test cases, two per new word and one crisis inside a mode: [evals/RESULTS.md](evals/RESULTS.md#new-in-040).
- The short paste-in was tightened to fit the new words under 1,100 characters. To make room, it no longer has the lines about sorting messy thoughts and keeping the same layout; the full paste-in and the skill still do.

## 0.3.0 (December 6, 2026)

What changed is listed in [evals/RESULTS.md](evals/RESULTS.md#new-in-030).
