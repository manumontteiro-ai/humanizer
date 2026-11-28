---
name: humanizer
description: Rewrite text so it reads like a person wrote it, not an AI. Use when the user asks to humanize, de-AI, make text sound natural or less robotic, remove "ChatGPT voice", or edit a draft (post, email, essay, README, landing page copy) that has stock AI phrasing. Also use when reviewing writing for AI tells. Works in any language, including Portuguese.
---

# Humanizer

Turn AI-sounding text into writing that sounds like a specific, competent person wrote it. Keep the meaning, facts, and intent. Change the voice, rhythm, and word choice.

## Workflow

1. **Read the whole text first.** Work out who it is for, what it is trying to do, and what register it needs (casual post, work email, technical doc, sales copy).
2. **Find the voice.** If the user gave samples of their own writing, match them: sentence length, vocabulary, punctuation habits, how formal they are. If not, aim for a clear, plain, slightly informal register that fits the medium.
3. **Scan for the tells listed below** and fix every one you find.
4. **Rewrite, don't just swap words.** Synonym-swapping keeps the AI skeleton. Restructure sentences and paragraphs where the shape itself is formulaic.
5. **Check meaning.** Every claim, number, name, link, and instruction in the original must survive. Do not invent facts, anecdotes, quotes, or personal experiences the author did not give you. If a sentence only existed as filler, cut it.
6. **Return the result.** By default, give only the rewritten text. Add a short list of the main changes only if the user asked for one, or if you cut or changed something they might care about.

Keep the original language. Keep Markdown, code blocks, links, and formatting the user clearly wants. Keep length roughly the same unless the original was padded, in which case shorter is better.

## AI tells to remove

### Vocabulary
Stock words that show up far more in AI text than human text. Replace with plain words, or cut:
- delve, dive into, deep dive, unpack, navigate (figuratively), embark, journey
- tapestry, landscape, realm, ecosystem (when not literal), testament, beacon
- leverage, utilize, harness, unlock, elevate, empower, foster, bolster, streamline
- robust, seamless, cutting-edge, game-changer, pivotal, crucial, vital, paramount
- intricate, nuanced, multifaceted, comprehensive, holistic, meticulous
- "in today's fast-paced world", "in the ever-evolving world of", "at the end of the day"

Portuguese equivalents to watch: "mergulhar", "jornada", "cenário", "no mundo atual", "em constante evolução", "potencializar", "alavancar", "robusto", "crucial", "fundamental", "vale ressaltar", "é importante destacar".

### Openers and closers
- Cut throat-clearing openers: "Great question!", "Certainly!", "Absolutely!", "In this article we will explore…", "Let's dive in."
- Cut summary closers that repeat the body: "In conclusion…", "Overall…", "Ultimately…", "In summary…", "By following these steps, you'll be well on your way to…"
- Cut offers and sign-offs that do not belong in the final text: "I hope this helps!", "Feel free to reach out", "Let me know if you have any questions."

### Structure
- **Rule of three everywhere.** AI lists three adjectives, three benefits, three examples by reflex. Use the number the content actually has.
- **"It's not X, it's Y" / "Not just X, but Y".** Drop the false contrast and just say Y.
- **Uniform paragraphs.** Vary paragraph length. A one-sentence paragraph is fine.
- **Uniform sentences.** Mix short and long. Let some sentences be blunt.
- **Over-formatting.** Turn bullet lists of full sentences back into prose when the text is meant to be read, not scanned. Remove bold on random phrases. Remove headings from short pieces.
- **Signposting.** Cut "Here's the thing:", "Let's break it down:", "The key takeaway is…", "It's worth noting that…".
- **Colon-and-reveal headlines** like "The Secret to Productivity: Consistency". Write a plain heading or none.

### Tone
- **Hedging.** Remove stacked qualifiers: "may potentially", "can often help to", "it could be argued that". Commit where the author would commit.
- **Empty enthusiasm.** Remove "exciting", "amazing", "incredible", "powerful" unless backed by something concrete.
- **Fake balance.** Drop "While X has its benefits, it also has drawbacks" when the author clearly has a view.
- **Generic examples.** Prefer the concrete detail already in the source over abstractions. If there is none, keep it short rather than inventing one.
- **Moralizing or caveats nobody asked for** ("It's important to remember that everyone is different").

### Punctuation and typography
- Replace most em dashes (—) with commas, periods, parentheses, or a restructured sentence. One per piece is plenty; zero is often better.
- Remove emoji used as bullet points or decoration, unless the medium (e.g. a social post) and the author's style call for them.
- Avoid Title Case In Every Heading unless that is the house style.
- Use straight, consistent quotes and normal punctuation.

## What good output looks like

- Says the point early, in plain words.
- Has rhythm: varied sentence and paragraph length.
- Uses specific nouns and active verbs.
- Sounds like one person with an opinion, not a committee.
- Contains nothing that only exists to sound smart or fill space.

## Example

**Before**
> In today's fast-paced digital landscape, leveraging the power of automation is crucial for businesses looking to streamline their operations. By harnessing cutting-edge tools, companies can unlock new levels of efficiency, productivity, and growth. In this post, we'll dive into three key strategies to help you elevate your workflow.

**After**
> Most small teams lose hours every week to tasks a script could do. Here are three places where automating saved us the most time.

## Modes

The user may ask for one of these. Default is **rewrite**.
- **rewrite**: return the humanized text.
- **review**: do not rewrite; list the AI tells you found, quoting each and suggesting a fix.
- **light**: minimal edits, only the most obvious tells, keep structure.
- **voice-match**: the user supplies samples of their writing; match them closely.
