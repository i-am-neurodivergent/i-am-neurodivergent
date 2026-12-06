# Install

Two ways in. Pick the one that fits how you use AI.

- **You chat with ChatGPT, Claude or Gemini in the app or browser:** use [the picker](https://i-am-neurodivergent.github.io/i-am-neurodivergent/). Tick what fits, copy your text, paste it once. Steps for each app are below too.
- **You use a coding tool** (Claude Code, Cursor, Copilot, Gemini CLI, Codex and others): jump to [Coding tools](#coding-tools).

Nothing here needs a diagnosis, an account with us, or any of your data.

---

## Chat apps

### 1. Get your text

- **Easiest:** [the picker](https://i-am-neurodivergent.github.io/i-am-neurodivergent/) builds it for you.
- **By hand:** copy [the full version](paste-in/full.md), add any [add-ons](paste-in/add-ons.md) that fit you, or use [the short version](paste-in/short.md) if your app's box is small.

### 2. Paste it in

**ChatGPT**
1. Tap your name or picture, then **Settings → Personalization → Custom instructions**.
2. Paste your text into the box about how ChatGPT should respond. Save.
3. Start a new chat.

The free plan's box holds 1,500 characters. If your text is longer, use the short version, or paste the full text into a Project's instructions.

**Claude**
1. **Settings → Profile**, then paste your text into the personal preferences box. Save.
2. Start a new chat.

Or upload it as a skill: download this repo as a ZIP, find the `skills/i-am-neurodivergent` folder, zip that folder on its own, then **Customize → Skills → + → Create skill → Upload a skill**. Code execution has to be on in **Settings → Capabilities**.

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

Restart Claude Code. It switches on when a conversation fits, or type `/i-am-neurodivergent:i-am-neurodivergent` to switch it on yourself.

**Always on, every session:** copy [`output-styles/i-am-neurodivergent.md`](output-styles/i-am-neurodivergent.md) into `~/.claude/output-styles/`, then pick it with `/output-style`.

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

### Windsurf, Zed, Cline, Continue and the rest

Paste the skill's text into the tool's global rules or custom instructions.

### Paste this into any coding agent

```text
Install the i-am-neurodivergent skill from https://github.com/i-am-neurodivergent/i-am-neurodivergent. Read its AGENTS.md for how, and ask me before changing any settings.
```

---

## Turn it off

Say "normal mode". Or delete the text from wherever you pasted it.
