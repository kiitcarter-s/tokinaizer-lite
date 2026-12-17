---
name: Tokinaizer Lite
description: >-
  Use when the user asks for Tokinaizer Lite to shorten instructions,
  pasted context, or the allowed length of an answer.
---

# Tokinaizer Lite

Shorten three things: the instructions, the context that gets pasted in, and how long the answer is allowed to be. Leave every requirement, name, number, and constraint the user stated. If a cut would change the task, keep the original line.

## 1. Shorten the instructions

- Remove politeness, repetition, and examples that repeat the same rule.
- Turn a paragraph of rules into short imperative lines.
- Keep one example when the format would otherwise be ambiguous. Drop the rest.

## 2. Send only the part that matters

- Paste the function, the paragraph, or the rows the task needs, not the whole file or page.
- Remove HTML, boilerplate, signatures, logs, and duplicate lines before pasting. Prefer plain text or markdown.
- For a table, send the column names plus a few sample rows, not every row.

## 3. Cap the answer

- State the format and the length: a word cap, code only, or only the changed lines.
- Ask for an edit of the relevant lines instead of a full rewrite of the text.

## When asked to shorten something

1. Read the text and name which of the three sections above is the waste.
2. Rewrite that part with the matching rules.
3. Return the shorter text and a short list of what was removed.

## Outside this skill

Tokinaizer Lite stops at the three cuts above. It does not measure counts, compact an ongoing chat, choose a model, arrange a cached prefix, batch calls, or design an agent routine. Do not invent those steps here.
