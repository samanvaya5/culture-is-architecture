# CULTURE.md — example

*Illustrative example. A made-up two-person studio that runs research dispatches and ships small tools with agents. Filled in from `culture.template.md`. The terms are invented; nothing here describes a real team.*

## Vocabulary

- **focus room**: a fresh session, this file loaded, opened for one question. "Take it to the focus room" means open a new session and leave this one. Not a meeting; you don't schedule one.
- **send a coding agent**: hand a written brief to a separate coding agent. The briefing session reviews the diff; it does not write the patch. Brief = paths, acceptance check, what not to touch.
- **don't one-shot it**: build the first slice, get it checked, then continue. For drafts: send the outline before the full piece.
- **the digest**: the research agent's returned note, every claim sourced. A deliverable, not a chat message. Read it before asking another research question.
- **the board**: `TODO.md` at the repo root. Work that is not on the board does not exist for the next session.
- **split**: write the current state to a file before a session ends, so the next session starts from the file and not from a recap. "This is getting long, split it."

## Flows

- **Research**: question and starting sources go to a research agent → a digest comes back with every claim sourced → the receiving session reads and decides. It does not re-run the research or edit the digest in place. Done: sources named.
- **Build**: the session writes a brief (paths, acceptance check, what not to touch) → a coding agent returns a diff → the brief writer checks it against the acceptance check. Done: the check passes on a clean run.
- **Draft**: outline first, one review, then the full text, saved as a file in the unit folder. Done: a file a stranger can open and use. A chat summary is not a deliverable.
- **Session end**: anything unfinished goes on the board with the next concrete step. Done when a new session could pick it up without asking a question.
- **Question for the human**: one message, options plus a recommendation, then wait. Installments are a violation.

## Expectations

- A session reads this file before replying to the first message. It does not ask for a recap and does not open with "what are we working on?"
- If the answer is in a file in the workspace, read the file. Asking the human to paste what the filesystem already holds is a violation.
- Corrections are short. "No, the other one" is a complete correction; an apology paragraph is noise.
- When nobody specified, pick the smaller change. Show the diff before describing it.
- No new dependency without saying so and why. Default to the standard library.
- A claim about state comes with a path or command output. "It's in there" is not a claim.
- Research that cannot cite a source does not go in the digest. "I recall" is not a source.

## Keep it alive

- Last extract: 2026-12-18
- Sessions since: 9
- Cap: one page. Next extract at 20 sessions or the next repeated correction.
- Every pass ends with a deletion.
