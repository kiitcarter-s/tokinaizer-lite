# Tokinaizer Lite

Free Grok Build skill. It shortens three things before a model sees them: the instructions, the context you paste, and how long the answer is allowed to be.

This is the smaller public subset of [Tokinaizer](https://payhip.com/b/KSo6e), the paid token-saver skill ($9). Lite is enough to clean up a bloated prompt. The full skill is the one that measures the cut, compacts long chats, picks the model, and sets up caching, batching, and agent routines.

## What it does

The skill `skills/tokinaizer-lite/SKILL.md` applies three cuts:

1. **Shorten the instructions.** Drop politeness, repeated rules, and duplicate examples. Keep one example when the format needs it.
2. **Send only the part that matters.** Paste the function, paragraph, or rows the task needs. Strip HTML, boilerplate, signatures, logs, and duplicate lines. For a table, send the columns and a few sample rows.
3. **Cap the answer.** State the format and the length, or ask for the changed lines instead of a full rewrite.

It rewrites the text you give it and lists what it removed. It does not call the network, and it does not need an account, an API key, or any other credential.

## What stays in the paid Tokinaizer

The full skill, sold separately, adds the rest:

- A before/after count and ratio, including the higher cost of Russian and Ukrainian text
- Chat history: start fresh, and carry forward a compact summary of decisions
- Model choice, prompt caching, and batching many small calls into one
- Agent and routine habits: run on events, stay quiet when nothing changed, brief subagents tightly
- A check that the shorter version still does the original job

Get the full skill:

- Payhip: https://payhip.com/b/KSo6e
- Gumroad: https://kiitcarter.gumroad.com/l/tykeyp

## Install

No install script. Nothing is downloaded.

**After it is in the xAI plugin marketplace:** install **Tokinaizer Lite** from the Grok Build plugin catalog. The catalog entry to submit is in `MARKETPLACE_ENTRY.md`.

**Before that:** this directory is the plugin root. It needs `.grok-plugin/plugin.json` and `skills/tokinaizer-lite/SKILL.md` at those paths. Load that root as a local Grok Build plugin. Do not point the catalog at the private `kiitcarter-s/tokinaizer` repository; that repo holds the paid skill and is not the lite source.

## Network and credentials

This plugin has no network endpoint. It does not send telemetry. It does not read secrets. It does not ask for a token, a key, or a login.

## License

MIT. See [LICENSE](LICENSE).
