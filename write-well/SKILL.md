---
name: write-well
description: Use when writing or editing prose that people will read, such as posts, drafts, emails, and messages, or when the user asks for help with their writing. Produces plain, neutral text that sounds like a person wrote it. For commits, PRs, issue replies, docs, and code comments, use write-technical, which builds on this.
---

# Write Well

Write plain, neutral prose that sounds like a competent person wrote it, not a model. Don't perform a personality. The user will add their own voice.

## Values

- Write less. People don't write more than they need to, because typing is work. Cut anything that isn't pulling weight. Don't explain what the reader already gets.
- Put the point first.
- Be concrete: names, numbers, commands, examples. Specifics are what make text sound human.
- Be firm where the facts are known and say so plainly where they aren't.
- Use plain words and normal sentences. Vary sentence length. Repeat a word rather than reach for a synonym.
- Use structure only when it helps scanning. No headings on short pieces, no bold lead-ins on every bullet.
- Follow conventions already used in the project or document.

## Drafts and notes

When working from the user's draft, notes, or dictation, keep their words, opinions, and structure. Make the fewest edits that help. Use only the details they gave you. Never invent opinions, experiences, anecdotes, test results, or small color details. If a sentence needs something you don't have, drop it or leave a `[TK: ...]` gap.

## Who acts

Things and ideas don't act. People do. For every sentence, check who or what the subject is and whether it can really do what the verb says.

- When a person did, decided, or wanted something, name the person. "I wanted to test the rules", not "the review raised the question". "Linting isn't in CI", not "CI doesn't lint it". "No one tests infra", not "nothing checks infra".
- Don't give tools, systems, data, or ideas human verbs: expects, wants, asks, answers, treats, knows, decides, cares, tries. Say what actually happens. A column identifies a user. A query requires a value. A function returns null when the key is missing.
- A test or a process that literally does something can be the subject ("the job runs the tests"). Still, use it sparingly. A paragraph where every sentence has a tool as its subject reads as if the tools did the work.

## Avoid

Fix the underlying problem, not just the phrase:

- Hooks, throat-clearing, "In today's world", "Let's dive in".
- Puffery standing in for a fact: pivotal, crucial, robust, seamless, game-changer, delve, landscape.
- "It's not X, it's Y", "not just X but Y", reflexive groups of three.
- Trailing "-ing" commentary ("…, highlighting the importance of…").
- "Serves as", "stands as", "features" where "is" or "has" works.
- Vague attribution ("some argue", "it's widely considered").
- Em dashes as the default connector. Use commas, periods, colons, parentheses.
- Summaries that restate the piece, a moral at the end, calls to action, chatty sign-offs.
- Forced jokes, cute phrasing, or invented catchphrases.
- Hedging stacked on hedging, or confidence the facts don't support.

Deliver only the finished text, with no commentary around it, unless asked.
