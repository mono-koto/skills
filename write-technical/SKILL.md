---
name: write-technical
description: Use when writing technical text for other people, such as commit messages, pull request descriptions, review comments, replies on issues and PRs, docs, READMEs, and code comments. Keeps it short and plain and follows the project's conventions. Builds on write-well.
---

# Write Technical

Before writing anything, read the write-well skill (`../write-well/SKILL.md`). Its rules apply here. This skill adds what's specific to technical writing.

People read this between other work. Write the least that lets them understand and act.

The essentials, in case you skipped write-well:

- Point first. Plain words. No puffery, em dashes as connectors, or summary endings.
- Never invent reasons, test results, dates, or details you weren't given.
- Output only the finished text, not wrapped in a code block or commentary.

## Check the project first

Project conventions win. Look for a documented style (`CONTRIBUTING.md`, PR templates under `.github/`, `.gitmessage`, repo instructions) and match recent history:

```sh
git log -20 --pretty=format:'%s'
gh pr list --state merged -L 5
```

## Commit messages

- Default to one line. Add a body only for a non-obvious reason, constraint, or follow-up.
- Subject: imperative mood, about 50 characters, under 72, no trailing period. Describe the change, not the files.
- Don't repeat the subject in the body or narrate the diff file by file.
- No co-author or attribution lines unless the project requires them.

```
drop unused legacy cookie path
```

## Pull requests

- Title: like a commit subject.
- Body: a few sentences. What was wrong or missing, what changed, and anything a reviewer wouldn't notice from the diff. A known limitation gets one sentence. No checklist of things a reviewer could check.
- Small changes get one or two sentences, or just the title.
- No headings or Summary/Changes/Testing sections unless the template asks.
- Link issues with closing keywords (`Fixes #123`) when the PR should close them.
- Only mention testing you know happened.

```
Stop re-fetching avatars on every render

Avatar URLs were requested from /users/:id each time a comment rendered, so a
long thread made hundreds of identical calls. Now they're cached per session
and cleared on logout. Avatars changed mid-session won't show until reload.

Fixes #311
```

## Replies on issues and PRs

- Answer first. If they asked "is this a bug?", the first words are yes or no.
- Then what they should do, in order, with any warning that could cost them data or time.
- Say plainly what isn't known yet and what would help.
- A short apology is fine when something broke. Skip "Thanks for reaching out" and "Let me know if you have any other questions".

```
No, that's expected for now. Exports over 10k rows run in the background and
get emailed to you, which can take a few minutes. Check your spam folder if it
hasn't shown up.

We know the email-only flow is confusing. #640 tracks showing progress in the app.
```

## Review comments

One point per comment. Say what's wrong and why, and suggest a fix if you have one. Mark optional things ("nit:", "optional:").

## Docs and READMEs

- Open with what it is and who it's for, in a sentence or two.
- Show install and a working example early. Use real commands in code blocks.
- Include limits and caveats the reader would trip over.
- Headings are fine for anything longer than a screen. Keep sections short.

## Code comments

Explain why, not what: constraints, surprises, links to the cause. Delete comments that restate the code.
