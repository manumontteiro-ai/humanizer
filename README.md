# humanizer

A Claude Code plugin that rewrites AI-sounding text so it reads like a person wrote it. It strips stock phrases ("delve", "in today's fast-paced world"), filler openers and closers, reflexive lists of three, heavy hedging, em-dash overuse and over-formatting, while keeping the meaning, facts and the author's voice.

Works in any language, with extra checks for Portuguese.

## What's inside

| Component | Path | What it does |
|---|---|---|
| Skill | `skills/humanizer/SKILL.md` | Claude loads it on its own when you ask to humanize or de-AI some text, or to review writing for AI tells. |
| Command | `commands/humanize.md` | `/humanizer:humanize <text or file> [--review \| --light]` |

## Install

From GitHub (once this folder is pushed to `github.com/manumontteiro-ai/humanizer`):

```
/plugin marketplace add manumontteiro-ai/humanizer
/plugin install humanizer@balder
```

From a local folder while developing:

```
/plugin marketplace add C:\Users\manum\Aplicativo\humanizer
/plugin install humanizer@balder
```

Or load it for a single session without installing:

```powershell
claude --plugin-dir C:\Users\manum\Aplicativo\humanizer
```

## Usage

```
/humanizer:humanize drafts/launch-post.md
/humanizer:humanize --review "In today's ever-evolving landscape, we delve into..."
```

Or just ask: "make this email sound less like ChatGPT", "humaniza esse texto".

Modes: **rewrite** (default), **review** (list problems, don't rewrite), **light** (minimal edits), **voice-match** (paste samples of your own writing and it matches them).

## License

MIT
