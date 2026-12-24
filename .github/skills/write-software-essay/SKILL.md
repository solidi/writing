---
name: write-software-essay
description: Draft, revise, or review a software engineering essay in Douglas Arcuri's voice (career, management, tools, developer culture, agents, video-game-as-systems). Use when asked to write, draft, extend, or retell a software essay, or to run the banned-word pass on one. Not for toy, history, or gear-review essays.
---

# Write Software Engineering Essay

Produce a draft that matches the corpus. The context files hold the voice rules; this skill is the workflow. Do not restate the rules here, load them.

## 1. Load context

Read in order:
1. `ai/writing-context.md` — hub voice, universal rules, Learning log (newest first).
2. `ai/software-context.md` — structures A–F, devices, opening and closing moves, Learning log.
3. `writing-editing.md` — banned words and filters.

If the subject is toys, railroad or regional history, or gear buying, stop and route to the matching spoke instead.

## 2. Pick the shape (ask only what is missing)

Settle these from the request; use `ask_user` for any that are unclear:
- **Structure:** A definitional ("What is a [Role] Anyway?"), A2 trait ("Having [Quality]"), B imperative ("How to …"), C memoir, D listicle, E deep dive, F rant. Read one exemplar of that structure from the exemplar list in `software-context.md` before drafting, and match its length.
- **Book section:** name the Deconstructive Software Ramblings section it would join (table in `software-context.md`). If none fit, confirm it is a software essay.
- **Source trigger:** private (a one-on-one → role noun, singular *they*, no name), public (post or list → name, link, extend its numbering), or a retelling of an earlier essay (keep the skeleton, change the narrator, mirror the beats).
- **Evidence move:** lived practice. If it cannot be cited without exposing a person or employer, use a composite **Scenario** / **Action** pair or unnamed composite tales. Never invent facts about real, named people.

## 3. Draft

Use the file conventions of the corpus:
- **Filename:** `NNN-kebab-title.md`, where `NNN` is the next number (check the highest existing prefix; ignore `xx-` files).
- **Header block:** `# Title`, optional `## Subtitle` (one clause), a hashtag line (`#a, #b`), then `![Photo: credit](images/NNN-01.jpeg)`. The image may not exist yet; say so.
- **Body:** small-caps bold opener (`**FIRST WORDS**`) at the top, and at each H2 in multi-section pieces. 1–2 H2s for anything over ~400 words. Paragraphs 3–4 sentences, shorter at turns.
- **Links:** inline; 2–5 for short, 8–15 for medium. Link sibling essays by their published dev.to or Medium URL, not the local path (see `README.md`). Verify any new external link resolves (`curl -sL -o /dev/null -w "%{http_code}"`).
- **First mention** of a tool, framework, or product gets a 4–10 word descriptor.
- **Close** on a turn, the archetype's spoken line, or a quiet resolution. No motivational sendoff, no summary. Prefer a personal admission over an asterisked sign-off for reflective pieces.
- **Tail:** `## Social Post` (2–4 sentences plus hashtags and the URL), then `### Posted`. Use `TBD` for thanks and URL until the author supplies them.
- **Profanity** asterisked (`sh*t`). Em-dash closed up (`word—word`) when used.

## 4. Edit passes (in this order)

1. Active-voice flip. Every short sentence has its own verb.
2. Banned words and phrasings from `writing-editing.md`. Respect per-paragraph caps (`that`, `was`, `this`, `had`, `would`, `can`). Leave quoted text unchanged, but include it in paragraph counts and edit surrounding narration to meet the caps. Deliberate italic winks are exempt; flag them rather than hiding them.
3. "And", "or", "of", "can", "-ly" filters. Escher-sentence and tautology scan.
4. Replace vague nouns with proper nouns, and adjectives with numerals, where recoverable.
5. Screenreader read-through.

For the banned-word pass, count the capped words per paragraph with a short script rather than eyeballing.

## 5. Return

Reply concisely with: file path, word count and the exemplar it mirrors, the book section, placeholders left (image, thanks, URL), and any exceptions kept on purpose. Do not commit and do not edit `README.md` unless asked.

## 6. After the author edits

When the author returns an edited version, diff against the draft, then:
1. Ask the four write-back questions in `ai/writing-context.md` (new pattern, banned-word change, sharper exemplar, voice miss).
2. Add dated bullets, newest first, to the Learning log of `ai/writing-context.md` and `ai/software-context.md`.
3. Flag inconsistencies left in the file (mismatched URLs, placeholder text, hashtag drift) before the pull request.
