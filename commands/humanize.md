---
description: Rewrite text or a file so it sounds human-written, not AI-generated
argument-hint: [file path or text] [--review | --light]
---

Use the `humanizer` skill on the input below.

Input: $ARGUMENTS

- If the input is a path to an existing file, read it, humanize its prose (leave code, front matter and links intact), and show the rewritten version. Ask before overwriting the file.
- If the input is plain text, return the humanized text.
- If the input is empty, ask the user to paste the text or give a file path.
- `--review`: list the AI tells found with suggested fixes instead of rewriting.
- `--light`: make only minimal edits.
