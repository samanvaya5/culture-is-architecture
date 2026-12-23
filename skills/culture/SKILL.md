---
name: culture
description: Build a CULTURE.md from the user's sessions, or load an existing one at session start so an agent begins as a colleague, not a stranger.
---

# Culture

Every session starts as a stranger. A recap tells an agent what happened; a `CULTURE.md` gives it what a colleague has: the vocabulary, flows, and expectations of this project. This skill builds that file from the user's own transcripts, and makes an agent read it before it answers.

Two jobs:

1. **Load**: at session start, read `CULTURE.md` and work from it.
2. **Build**: turn recent sessions into `CULTURE.md`, then keep it current.

## When to use

- The user says the agent keeps starting from zero, forgets the project's terms, or has to be corrected twice on the same thing.
- The user asks for a `CULTURE.md`, a "culture file", or to turn past sessions into instructions.
- A `CULTURE.md` exists at the project root and a session is starting.
- The user wants a new agent to read the culture before it replies.

It works on any project where the same agent meets the same work more than once. One file, about five minutes to fill. Not for long-term fact storage, recaps, or setup docs; `AGENTS.md` owns commands and layout.

## Install

- **Claude Code:** copy this file to `.claude/skills/culture/SKILL.md` in the project, or `~/.claude/skills/culture/SKILL.md` to make it available everywhere.
- **Pi:** copy this file to `.pi/skills/culture/SKILL.md`.
- **Codex or any agent that reads `AGENTS.md`:** keep this file at `skills/culture/SKILL.md` and add the trigger line from Build step 7 to the project's `AGENTS.md`.
- The trigger line is what makes loading automatic. Do not skip it.

## What goes in CULTURE.md

Three sections, nothing else:

- **Vocabulary**: words the user uses in a way that is specific to this project. Not dictionary definitions. The phrase, what it means here, one real quote.
- **Flows**: how work moves. What gets dispatched to which agent or tool, in what order, and what "done" means.
- **Expectations**: the defaults nobody wrote down. What to check before asking, what to touch without asking, what counts as broken.

Keep out:

- Recaps of past sessions. That is memory, and memory is the thing this replaces.
- Project facts the repo already states (stack, commands, layout). Put those in `AGENTS.md`.
- Principles and mission statements ("be helpful", "write clean code"). They do not change behavior.
- Secrets, tokens, personal data.

Every line carries provenance: a session date or a quote from the user. If you cannot cite it, cut it.

## At session start

Do this before answering the first request.

1. Look for `CULTURE.md` at the project root (the directory that holds `.git`). If there is none, continue as normal. Do not create one unless the user asks.
2. Read the whole file. It is short by design.
3. Apply it:
   - Use its vocabulary as if you had always known it. Do not define the terms back to the user.
   - Follow its flows wherever they apply. A flow beats your general default.
   - Treat expectations as your default posture, not a checklist to recite.
4. Order of authority: the user's current message, then `AGENTS.md`, then `CULTURE.md`, then your own defaults. If two conflict, follow the more specific one and mention the conflict once.
5. Do not summarize `CULTURE.md` or announce that you read it. Start on the work.
6. At the end of the session: if the user corrected you on something the file should have covered, or confirmed a non-obvious choice, add one line under the right section with today's date. Tell the user in one line what you changed. If the file is over 60 lines, compress first (see Maintain).

## Build CULTURE.md from sessions

### 1. Find the transcripts

Ask for the path if you do not know it. Defaults:

| Agent | Where sessions live |
|---|---|
| Claude Code | `~/.claude/projects/<project-slug>/*.jsonl` (the slug is the project path with `/` replaced by `-`) |
| Codex | `${CODEX_HOME:-~/.codex}/sessions/**/*.jsonl` |
| Pi | `${PI_CODING_AGENT_DIR:-~/.pi/agent}/sessions/<encoded-cwd>/` |
| Other | the session folder it was configured with, or exported transcripts |

If there are no transcripts, any folder of the user's own notes about the project works as a fallback. Sessions are better because they show corrections; notes mostly show conclusions.

Transcripts contain the user's prompts and file contents. Read them locally. Do not upload them anywhere unless the user says so.

### 2. Pick a sample

Start with the 5 most recent sessions, or everything from the last 30 days if the last 5 are thin. Stop reading when three sessions in a row add nothing new. More than 10 sessions rarely produces another line, only noise.

### 3. Read for corrections, not summaries

Read the user turns first. Skip tool output. Read assistant turns only around a correction, to see what was corrected and what the user said instead. In JSONL transcripts, filter for user messages with a small script before reading if the files are large.

### 4. Extract candidates

For each session, pull out:

- **Vocabulary**: a candidate when the user uses a phrase without explaining it, or when the agent misreads a phrase and gets corrected. Record the phrase, what it means here in one line, and the quote with its date.
- **Flows**: a candidate when the user says "do X first", "don't one-shot it", or rejects work because the order was wrong. Record the trigger, the steps, and what done looks like.
- **Expectations**: a candidate when the user says "why did you...", "I shouldn't have to say this", or accepts something unusual without comment. Record the default that should have fired and the correction that revealed it.

### 5. Cut

Ask of every candidate line: without this line, would the next session act differently? If no, cut it. If it restates the README or `AGENTS.md`, cut it. If two lines say the same thing, keep the sharper one. The target is 15 to 40 lines total.

### 6. Write the file

Save as `CULTURE.md` at the project root. Use `culture.template.md` from this repo if you have it; otherwise this skeleton:

```markdown
# CULTURE.md — <project>

Last updated: <YYYY-MM-DD>
Sources: <session folder or transcript names>

## Vocabulary
- "term" — what it means here. "<quote>" (<date>)

## Flows
- <trigger>: <steps>. Done = <definition>. (<date>)

## Expectations
- <default posture>. (<date>)
```

### 7. Review and wire it in

Show the user the file. Ask two questions: "What is wrong?" and "What have you had to say more than once?" Delete anything they mark wrong. Add nothing without a quote or a date.

Then get the whole file in front of the agent before its first message. In order of reliability:

1. If the harness builds the system prompt from a template, include `CULTURE.md` there verbatim.
2. Otherwise add this line to `AGENTS.md` at the project root (create the file if it is missing), or to `CLAUDE.md` if the project already uses one:

   ```
   At the start of every session, read CULTURE.md in full before responding. Treat it as priors, not rules. Do not summarize it back.
   ```

3. If the harness has a session-start hook, have it print the file.

The `AGENTS.md` line is the portable one. Without one of the three, the skill only runs when someone remembers it exists.

### 8. Check that it works

Start a fresh session and send it something you would send a colleague: no definitions, no context. The first reply should use a working word correctly or name the next move. If it asks what a term means, the loader did not fire; check step 7. If it recites the file back ("According to CULTURE.md..."), the file is too long or too rule-like.

### Copy-paste prompt

```
Read my last 5 sessions in <SESSION_DIR>.
Build CULTURE.md at this repo's root from culture.template.md.
Extract only three things: vocabulary I use, flows for how work moves, expectations I have corrected you on.
Cite a date or a quote for every line. Cut anything that would not change what you do next session.
Keep it under 40 lines. Show me the draft before writing the file.
```

## Maintain

`CULTURE.md` should get denser, not longer.

- After a session that taught it something: add one line, dated, under the right section.
- No net growth. When you add a line, delete one.
- When a line stops being true: delete it. Leave no corrected line behind "for context".
- When the file passes a page (about 60 lines): merge duplicates, delete stale entries, rewrite the rest shorter.
- Once a month, reread the whole file with the user and ask which lines are dead.
- On a file that already exists, extract and compress in separate passes: one session returns candidate lines with quotes, a second folds them in. A single session asked to do both writes the file it wishes were true.

## Example

```
## Vocabulary
- "focus room" — a fresh session, culture loaded, opened for one question. "Take it to the focus room." (2026-06-23)

## Flows
- Code goes to a coding agent with a written brief; the briefing session reviews the diff. Don't one-shot it. Done means the test that failed now passes and nothing else changed. (2026-06-23)

## Expectations
- Run the tests before saying something works. "Check" means show the output. (2026-06-25)
- Ask before migrations or deletions. Do not ask to read files or run tests. (2026-06-25)
```

A full example lives in `examples/CULTURE.md`.

## What not to do

- Do not write a recap or a history section.
- Do not turn vocabulary into dictionary definitions. If the phrase would read the same in any project, it is not vocabulary.
- Do not add expectations the user never corrected you on.
- Do not let the file grow past one page.
- Do not apply one project's `CULTURE.md` inside another project. Vocabulary is local.
