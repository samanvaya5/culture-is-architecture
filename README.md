# Culture Is Architecture

**Your agent doesn't need more memory. It needs a culture.**

![Memory is fact retrieval. Culture is the shape of what comes next.](assets/hero.svg)

This repo is the argument, the field notes, and the working pieces from a month spent getting one thing wrong: an agent starts every session as a stranger, and I kept treating that as a memory problem. The [essay](ESSAY.md) has the thinking; the template and the skill are what you run. It's for people who run agents on the same work every day, and are tired of re-explaining the room.

## The idea

**Memory is fact retrieval. Culture is the shape of what comes next.**

Every session starts as a stranger. You walk in with a month of context. The agent walks in with nothing and re-derives it from the first message.

I tried everything that looked like an answer. Each one hit the same ceiling: it could tell me what happened, not what comes next.

Culture is the priors that make one response feel natural and another feel wrong: the vocabulary, the flows, what "done" means. You don't consult it. It's already doing the work.

You can't prescribe it, and a stateless agent has nothing to grow it from. So you inject, practice, extract, compress, repeat. Injection is the bootloader, not the product.

## What's here

| File | What | Time |
|---|---|---|
| [ESSAY.md](ESSAY.md) | The full argument: the stranger problem, why memory was the wrong answer, Dreyfus, stigmergy | 8 min |
| [FIELD-NOTES.md](FIELD-NOTES.md) | The month it came from: dates, attempts, numbers | 7 min |
| [MECHANISM.md](MECHANISM.md) | Vocabulary, flows, expectations: the spec and the loop | 6 min |
| [culture.template.md](culture.template.md) | Copy this into your repo and fill it in | 2 min |
| [examples/CULTURE.md](examples/CULTURE.md) | One filled example | 2 min |
| [skills/culture/SKILL.md](skills/culture/SKILL.md) | Builds CULTURE.md from your transcripts and loads it at session start | 7 min |
| [AGENTS.md](AGENTS.md) | Instructions for an agent visiting this repo | 1 min |
| [llms.txt](llms.txt) | Machine-readable index | 1 min |
| [sources/](sources/) | The research digests behind the essay, with links to the papers | 10 min |
| [PROVENANCE.md](PROVENANCE.md) | What was mine and what was the machine's | 2 min |

## Try it in 5 minutes

You need a project you already work in with an agent, and recent sessions to build from.

1. Copy the template into your project and fill it in.

   ```bash
   git clone https://github.com/samanvaya5/culture-is-architecture.git /tmp/culture
   cp /tmp/culture/culture.template.md ./CULTURE.md
   ```

   Write your words, your flows, what "done" means. `examples/CULTURE.md` is one filled in.

2. Put the skill where your agent reads it. For Claude Code, run this. For Codex or another harness that reads `AGENTS.md`, copy the folder into your project at `skills/culture/` and add the trigger line from `SKILL.md` to `AGENTS.md` instead.

   ```bash
   mkdir -p .claude/skills/culture
   cp /tmp/culture/skills/culture/SKILL.md .claude/skills/culture/SKILL.md
   ```

3. Start a new session and paste this:

   ```text
   Read CULTURE.md first. Then: <a task you have done before>
   ```

   Watch whether the agent asks what your words mean. When it gets one wrong, fix the line in `CULTURE.md`, not the prompt.

## What I tried that didn't work

Recaps. A narrative agent. A cognitive cartographer. A narrative historian. None worked, and all were the same thing wearing different paint.
The dates, the attempts, and the numbers are in [FIELD-NOTES.md](FIELD-NOTES.md).

## Sources

The papers and digests behind the essay: [sources/](sources/).

## Who made this

I'm Samanvay. I build with agents and write down what I find. [X: @SamanvayaY](https://x.com/SamanvayaY).

## What's missing

- The test is whether a new session answers like a colleague. That's a judgment: no baseline, no counterfactual, no score.
- How small can the file get before it stops working? No procedure finds the floor.
- "Denser, not larger" is a direction, not a method. No metric exists.
- Who prunes a line that stopped being true? No owner, no expiry check.
- Built in one workspace, one person, a handful of agents. Whether it ports is untested.

Open an issue if you try it and it fails, or if one of these already has an answer. Failed attempts are as useful as successes.

## License

[MIT](LICENSE).
