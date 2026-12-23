# The mechanism

An operational spec: the file, the loop, the injection. Argument in [ESSAY.md](ESSAY.md).

## What culture is here

Culture is the part of a working environment that teaches the next session how to be here before the first message arrives. It is one plain-text file of shared priors: the words that mean something specific here, the shape work takes, and the assumptions that make one response feel obvious and another feel wrong. No events, no recaps, no history. The filter: if a line only says what happened, cut it. If it says what comes next, keep it.

## Three layers

### Vocabulary

Working words. Phrases that mean something specific here and don't survive a dictionary. A pointer, not a contract: the meaning lives in use.

What goes in: terms with a local referent, verbs naming a procedure, prohibitions that encode a habit. Test: could a new session use it correctly in a reply? If a dictionary would do, cut it.

- *focus room*: a fresh session, culture loaded, opened for one question. "Take it to the focus room" means open a new session and leave this one. Not a meeting.
- *send a coding agent*: hand a written brief to a separate coding agent. The briefing session reviews the diff; it doesn't write the patch.

### Flows

How work moves: who gets dispatched for what, what a handoff looks like, what "done" means and doesn't. The shape of the expedition, not the map.

What goes in: named moves with a trigger, a handoff, and a stop. A definition of done for each kind of work. The one or two things that never happen, and why.

- Research goes to a research agent, code to a coding agent. The session that receives a result doesn't edit it in place; it reads, decides, and dispatches a fix or makes the call.
- Done for a draft: a file a stranger can open and use. Done for research: every claim sourced. A chat summary is not a deliverable, and "done" is not a feeling.

### Expectations

The priors: what a session is before it starts, what is obvious, what counts as a violation.

What goes in: defaults when nothing is specified. Rejections with the reason attached. What otherwise gets asked every session: what to read, how to answer, how to correct.

- A session reads the culture file before replying, not after. It doesn't open with "what are we working on today?"
- Corrections are short. "No, the other one" is a complete correction; an apology paragraph is noise.

## The loop

The file is the current state of a loop, not a design. Skipping a step turns it into a wish list.

| Step | Input | Work | Output |
|---|---|---|---|
| **inject** | `CULTURE.md` | the file enters before the first message | a session carrying priors |
| **practice** | a real task | the session runs; the human corrects: "no", "not that", "send an agent" | a transcript with the corrections |
| **extract** | transcripts, the current file | read for moments the session didn't land: corrections, silent rewrites, abandoned paths, questions a colleague wouldn't ask | candidate lines, each with a quote |
| **compress** | candidates, the current file | keep what repeated or cost a real miss; fold duplicates; delete what stopped being true | a new `CULTURE.md`, same size or smaller |
| **repeat** | the new file | the next session starts from it | the next pass |

Rules that keep it honest:

- Extraction is its own session. Give it the transcripts and the current file; ask only for candidate lines with quotes. Extract first, compress apart. One session doing both writes the file it wishes were true.
- No net growth: a pass that adds a line deletes one. Every pass ends with a deletion; if nothing can be cut, the file hasn't been compressed. One page is the cap, held as a hypothesis.
- One correction is a data point. Write the line when it repeats, or when one miss was expensive.
- The contents change; the path doesn't. One file, one location. The next session reads the original, not a summary. Publishing and routing are the same act.

## Injection

A file not in context does nothing. Injection means the whole file is in the session before the model decides what is relevant. Pick the first mechanism the harness offers:

1. **System prompt.** Template the system prompt to include `CULTURE.md` verbatim. The prior is there before the first token.
2. **Startup file.** If the agent reads `AGENTS.md` or `CLAUDE.md` at startup, put the culture inline, or one line at the top: "Read CULTURE.md before replying."
3. **Session-start hook.** A script that prints `CULTURE.md` on start. Works where the harness exposes a start hook.

Don't put culture in memory search, a retrieval index, or a skill that loads when relevant. Relevance is decided after the prior applies. A recap is worse than nothing: it says what happened and lets the session infer the rest.

Keep the injected text identical to the file; no summarizer, no trimmed copies. Verify by behavior: the first reply uses a working word or names the next move. A question about context means the loader didn't fire.

## The colleague test

The file is working when a new session answers like a colleague. Send something you'd send a colleague, no definitions: "The extract pass should run Fridays." A session with the culture replies with the next useful question or the right move. One without asks what the extract pass is, asks for a recap, or proposes a path this workspace rejected last month.

Passing on the first reply:

- a working word used correctly, the file never quoted
- the next move named ("want me to send a coding agent with that brief?")
- a violation flagged instead of committed ("that's a one-shot; split it?")
- no request for background

The obvious failure asks what "focus room" means. The quieter one recites the file: "According to CULTURE.md..." A novice reads the rules aloud; an expert doesn't mention the culture, just responds.

Slower test: are you still writing full briefs before every session? If landing the colleague takes a paragraph, the file isn't carrying its weight.

## What is still unsolved

- **Minimum viable injection.** How small can the file get before it stops working? The target is smaller and denser every pass; no procedure finds the floor.
- **Density, not size.** "Denser, not larger" is a direction, not a method. Fold two lines into one when the second adds nothing. No metric exists.
- **Who prunes.** A line that was true last month and isn't now is worse than none. No expiry convention, no owner, no "still true" check.
- **Evaluation.** The colleague test is a judgment. No baseline, no counterfactual, no score. Did the file cause the session to land, or did the human get better at briefing?
- **Transfer and microcultures.** Built in one workspace, one person, a handful of agents. Whether the layers port without the examples, and how a pair's private words stay private, are untested.
