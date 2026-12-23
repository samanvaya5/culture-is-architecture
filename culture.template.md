# Your CULTURE.md

Copy this to `CULTURE.md` at the root of your workspace. Fill in what you would tell a new colleague in their first hour. One page is enough; ten minutes is enough for a first pass. Replace or delete the example lines. If you can't remember a moment you had to correct someone on a line, cut it.

If a line reads like a project fact, it belongs in a README. If it reads like a dictionary definition, cut it.

## Vocabulary

*Prompt: What phrase do you say that a new session would misread? What does it mean here? What is it not? Write the sentence you would expect back.*

- **focus room**: a fresh session, culture loaded, opened for one question. Not a meeting; you don't schedule one. "Take this to the focus room" means open a new session and leave this one.
- **send a coding agent**: hand a written brief to a separate coding agent. The briefing session reviews the diff; it does not write the patch. Brief = paths, acceptance check, what not to touch.
- **don't one-shot it**: build the first slice, get it checked, then continue. Applies to code and drafts.
- **term**: what it means here. Not: the thing it gets confused with. *Use: the sentence you'd say.*

What doesn't belong: project names, file lists, acronyms with a standard meaning.

## Flows

*Prompt: When X shows up, who does it? What does the next session receive? What would make you say "that's not done"?*

- **Research** → question and starting sources go to a research agent → a digest comes back with every claim sourced → the receiving session reads and decides. It does not re-run the work or edit the digest in place. Done: sources named.
- **Build** → the session writes a brief (paths, acceptance check, what not to touch) → a coding agent returns a diff → the brief writer checks it against the acceptance check. Done: the check passes on a clean run.
- **move** → trigger → who gets it → what comes back → how you know it's done.

What doesn't belong: a process manual. If it needs a diagram, it is out of scope.

## Expectations

*Prompt: What would a new session get wrong before you say anything? What do you never do here, and why? What would you not have to say twice?*

- A session reads this file before replying. It does not open with "what are we working on?"
- If the answer is in a file in the workspace, read the file. Asking the human to paste it is a violation.
- Corrections are short. "No, the other one" is a complete correction; an apology paragraph is noise.
- **default or violation**: the line that stops the mistake before it happens, with the reason.

What doesn't belong: values statements. If it doesn't change a reply, cut it.

## Keep it alive

- Last extract: YYYY-MM-DD
- Sessions since: 0
- Cap: one page. Next extract after about 20 sessions, or the first time the same correction lands twice.
- Every pass ends with a deletion. The loop is in [MECHANISM.md](MECHANISM.md).
