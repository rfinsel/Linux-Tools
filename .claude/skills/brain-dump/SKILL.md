---
name: brain-dump
description: Turn a messy stream-of-consciousness brain dump into a clean, structured Markdown note saved in the repo. Use when the user wants to dump unstructured thoughts, notes, meeting scribbles, or ideas and have them organized into a readable note with a summary, sections, and action items. Triggers include "brain dump", "dump my thoughts", "organize these notes", "capture this".
---

# Brain Dump

Take an unstructured brain dump from the user and turn it into a clean,
well-organized Markdown note saved in this repository.

## Input

The brain dump is whatever the user provides — typed text, pasted notes,
meeting scribbles, voice-transcribed rambling. It may be incoherent,
out of order, or contain a mix of facts, ideas, tasks, and questions.
That's expected. Do not ask the user to clean it up first.

If the user invoked the skill without providing any content, ask them for
the dump in one short prompt, then proceed.

## What to produce

Write a single Markdown file with this structure:

```markdown
# <Concise title derived from the content>

> Captured: <YYYY-MM-DD HH:MM>

## Summary

<2-4 sentence plain-language summary of what the dump is about.>

## Notes

<The substance, reorganized into logical sections with `###` subheadings
and bullet points. Group related thoughts together. Preserve the user's
meaning and any specifics (names, numbers, links) — do not invent details.>

## Action Items

- [ ] <Each concrete next step or task found in the dump.>

## Open Questions

- <Anything unresolved, ambiguous, or flagged as needing a decision.>

## Raw

<details>
<summary>Original dump</summary>

<The verbatim original text, unedited, inside a fenced block.>

</details>
```

### Rules

- Always keep the **Raw** section with the verbatim original so nothing is lost.
- Omit the **Action Items** or **Open Questions** sections only if there are
  genuinely none — never pad them with filler.
- Reorganize and lightly tidy grammar for readability, but never add facts,
  opinions, or conclusions the user didn't express.
- Keep the user's voice; this is their note, not your essay.

## Where to save

Save to `brain-dumps/YYYY-MM-DD-<short-slug>.md` (create the `brain-dumps/`
directory if it doesn't exist). The slug is 2-4 lowercase, hyphenated words
from the title. If a file with that name already exists, append `-2`, `-3`, etc.

Use the real current date and time for the timestamp and filename.

## After saving

Tell the user the file path and give a one-line recap of what you captured
(e.g. how many action items and open questions). Do not paste the whole note
back into the chat unless asked.
