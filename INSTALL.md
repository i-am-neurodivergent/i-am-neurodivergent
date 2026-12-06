# Install

Two ways in. Pick the one that fits how you use AI.

- **You chat with Claude, ChatGPT or Gemini in the app or browser:** use [the picker](https://i-am-neurodivergent.github.io/i-am-neurodivergent/). Tick what fits, copy your text, paste it once. Steps for each app are below too.
- **You use a coding tool** (Claude Code, Cursor, Copilot, Gemini CLI, Codex and others): jump to [Coding tools](#coding-tools).

Nothing here needs a diagnosis, an account with us, or any of your data.

---

## Chat apps

### 1. Get your text

- **Easiest:** [the picker](https://i-am-neurodivergent.github.io/i-am-neurodivergent/) builds it for you.
- **By hand:** copy [the full version](paste-in/full.md), add any [add-ons](paste-in/add-ons.md) that fit you, or use [the short version](paste-in/short.md) if your app's box is small.

### 2. Paste it in

**Claude**
1. **Settings → Profile**, then paste your text into the personal preferences box. Save.
2. Start a new chat.

Or upload it as a skill: download this repo as a ZIP, find the `skills/i-am-neurodivergent` folder, zip that folder on its own, then **Customize → Skills → + → Create skill → Upload a skill**. Code execution has to be on in **Settings → Capabilities**.

**ChatGPT**
1. Tap your name or picture, then **Settings → Personalization → Custom instructions**.
2. Paste your text into the box about how ChatGPT should respond. Save.
3. Start a new chat.

The free plan's box holds 1,500 characters. If your text is longer, use the short version, or paste the full text into a Project's instructions.

**Gemini**
1. **Gems → New Gem**. Name it.
2. Paste your text into **Instructions**. Save.
3. Chat with that Gem.

**Anything else**
Look for "custom instructions", "preferences", "memory" or "system prompt" and paste it there. If there's nothing like that, paste it as your first message.

### 3. Check it's working

Ask: "What are my instructions about how you answer me?" It should describe them back. Then try saying "too much" in the middle of a long answer.

### If it starts to fade

Long chats can make any AI drift back to its old habits. If it does, say "remember how I like answers", or start a fresh chat. Our tests so far are single messages, so long chats aren't measured yet.

---

## Coding tools

### Claude Code

```bash
claude plugin marketplace add i-am-neurodivergent/i-am-neurodivergent
claude plugin install i-am-neurodivergent@i-am-neurodivergent
```

Restart Claude Code. It switches on when you ask for it by name, use one of its words ("too much", "stuck", "low day", "decode this"), or ask for answers that fit how your brain works. It never switches on just because you mention a diagnosis. To switch it on yourself, type `/i-am-neurodivergent:i-am-neurodivergent`.

**Always on, every session:** the plugin also adds an output style. Type `/output-style` (or open `/config` → Output style) and pick i-am-neurodivergent. To switch back, type `/output-style default`.

### Cursor

Copy [`.cursor/rules/i-am-neurodivergent.mdc`](.cursor/rules/i-am-neurodivergent.mdc) into your project's `.cursor/rules/` folder.

### GitHub Copilot

Copy the text of [`skills/i-am-neurodivergent/SKILL.md`](skills/i-am-neurodivergent/SKILL.md) (everything below the first `---` block) into `.github/copilot-instructions.md` in your project.

### Gemini CLI

```bash
gemini extensions install https://github.com/i-am-neurodivergent/i-am-neurodivergent
```

### Codex and other tools that read `AGENTS.md`

Add the skill's text to your `AGENTS.md`, or point your tool at this repo and say: "Install the i-am-neurodivergent skill from https://github.com/i-am-neurodivergent/i-am-neurodivergent; read its AGENTS.md for how."

### Zed

Copy the whole `skills/i-am-neurodivergent` folder into `~/.agents/skills/`, where Zed looks for skills. Or paste the skill's text into a `.rules` file in your project.

### Windsurf, Cline, Continue and the rest

Paste the skill's text into the tool's global rules or custom instructions.

### Check it's working

In a coding tool, ask something with a long answer, then type "too much". The next reply should be one or two lines. To tell which version you have: the skill file says it in its `version` line, and the Cursor rule and output style say it in their first line.

### Paste this into any coding agent

```text
Install the i-am-neurodivergent skill from https://github.com/i-am-neurodivergent/i-am-neurodivergent. Read its AGENTS.md for how, and ask me before changing any settings.
```

---

## Update it

New versions are listed on [the project page](https://github.com/i-am-neurodivergent/i-am-neurodivergent).

- **Chat apps:** make a fresh text with [the picker](https://i-am-neurodivergent.github.io/i-am-neurodivergent/) and paste it over the old one.
- **Claude Code:**

  ```bash
  claude plugin marketplace update i-am-neurodivergent
  claude plugin update i-am-neurodivergent@i-am-neurodivergent
  ```

  Then type `/reload-plugins`, or start a new session.
- **Gemini CLI:** `gemini extensions update i-am-neurodivergent`
- **Anything you copied by hand** (Cursor, Copilot, Zed, `AGENTS.md`): copy the new text over the old.

---

## Turn it off

- **For one chat:** say "normal mode" or "stop neurodivergent mode".
- **Chat apps:** delete the text from wherever you pasted it.
- **Claude Code:** type `/output-style default` if you picked the output style. To remove it completely: `claude plugin uninstall i-am-neurodivergent@i-am-neurodivergent`
- **Gemini CLI:** `gemini extensions uninstall i-am-neurodivergent`
- **Anything you copied by hand:** delete the file or the text.
