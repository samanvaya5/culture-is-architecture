# Culture Is Architecture

## The stranger problem

Every session starts as a stranger. Not the human — the agent.

The human walks in already carrying thirty days of context: what we built, what we abandoned, what "focus room" means, which agent to dispatch for which problem, what "done" actually means. The agent walks in carrying nothing. It has to re-derive all of it, from the first message. And the human brain doesn't tolerate this. It expects a colleague — someone who already knows the vocabulary and what you're going to say before you say it.

When that expectation breaks, the trust boundary breaks. The brain stops throwing its random ideas at you, because it no longer knows if you'll catch them. This is the cold-start problem. Here is how we spent a month getting it wrong before we got it right.

## We tried memory first

We tried everything that looked like an answer. Recaps. A narrative agent. A cognitive cartographer. A narrative historian.

Each one hit a ceiling. Not because they were bad. Because they were the same thing wearing different paint: they were all memory. The recap tells you *what happened*. The narrative tells you *what the arc was*. The historian tells you *what was produced on which day*.

None of them tells you *what comes next*.

## Memory is not culture

Here is the raze. The problem is not memory. The problem is that we were treating "knowing the past" as if it were "knowing how to be here."

A colleague doesn't retrieve facts about your shared history. A colleague *predicts* — which idea you're circling, which corner you'll cut, what a phrase means inside this one working relationship. Because they share the same priors.

That is culture. And culture is not memory.

**Memory is fact retrieval. Culture is the shape of what comes next.**

## It's not a principle

When I first said "culture," everyone reached for the wrong tool. They tried to write it down as principles. Norms. Rules. A constitution for the system.

No. Humans don't remember principles. That is the whole point. You don't consult culture — you *are* it. It's not a rule you follow; it's a prior that makes one response feel natural and another feel wrong, before you've decided anything.

The science backs this up. Predictive processing says the brain is a prediction engine, and culture is the shared set of its expectations. *Thinking Through Other Minds* (Veissière, Constant, Ramstead, Friston, Kirmayer) put it cleanly — the primary regularity a human learns from is not the physical world, it is *other people's expectations*. And shared expectations make interaction cheap.

Schein says the same thing from the organizational side. Three levels: artifacts (visible), espoused values (stated), basic underlying assumptions (invisible). The invisible level runs the place, and it's invisible *because it works* — assumptions that work drop out of awareness, and you only notice your own culture when you meet a different one.

An agent that starts as a stranger has artifacts and espoused values. What it is missing is the third level — the shape of the response, the felt sense of what is "called for."

## The paradox that isn't

So you hit the obvious objection. Culture has to be emergent — you can't prescribe it. But a stateless agent has nothing to emerge *from* — you have to inject something at session start. Emergent versus injected. It looks like a contradiction.

It isn't. Dreyfus solved this for humans in the 1980s. Skill acquisition runs five stages — novice, advanced beginner, competent, proficient, expert. The novice *starts with rules*. The expert *drops them*. You cannot skip the novice stage; the rules are scaffolding, not the destination.

So the cycle is: **inject → practice → extract → compress → repeat.** Inject priors, not rules. Practice against real sessions. Extract what worked. Compress it — make it denser, not larger. Repeat until the priors are so reliable they drop out of awareness and the injection shrinks toward nothing.

That is how a stateless system arrives at culture. Injection is the bootloader, not the product.

## Three layers, not one

If culture is the shape of what comes next, what does it decompose into? Three operational layers. "Vocabulary" was already my word; "flows" and "expectations" are me naming the rest.

**Vocabulary** — not English words. Working words. The phrases that mean something specific *here*: "focus room," "send a coding agent," "don't one-shot it." You cannot write these as definitions; they carry meaning only in use, the way two engineers say "split" and both know which split.

**Flows** — how work moves. Which agent gets dispatched for what. What "done" means and what it doesn't. The shape of the expedition, not the map.

**Expectations** — the priors. What a session *is* before it starts. What is obvious. What is a violation. This is the invisible layer, the one Schein would call the basic assumptions, and the one no amount of recap has ever captured.

## Stigmergy: the coordination layer

There is a second reason culture beats memory, and it is about *how* culture gets written down — a layer folded in later, once the coordination mechanism was clear.

We kept trying to coordinate agents by messaging — agent A tells agent B, who tells agent C. Every hop is a lossy re-summarization under token pressure. Chain three handoffs and you are playing telephone with your own architecture.

Culture doesn't coordinate that way. It coordinates through the shared environment. Ants don't message each other — they leave pheromones, and the next ant reads the environment and acts. This is stigmergy: coordination by modifying shared state. A blackboard, not a phone tree. When you write the culture into the environment, the next session reads the original, not a summary of a summary — and the "who needs to know this?" routing decision disappears, because publishing and routing become the same act.

## What it enables

An agent that does not land as a stranger. A session that starts with the colleague already in the room. Not because we loaded a bigger recap, but because the environment now *predicts* the human the way a colleague does, before the first message.

## Why now

The field spent a year routing agents: orchestrators, message-passing. And a new paper — "Behavior is Not Enough" (arXiv 2609.26481) — just proved the thing everyone was dancing around. *Social norms cannot be identified from behavior alone.* The same cooperative equilibrium can reflect shared expectations, strategic incentives, or blind imitation — yet the entire coordination discourse treats behavioral convergence as proof of norm emergence. It is routing wearing a social mask.

Coordination is a social layer, not a routing layer. And nobody is building it. That is the open lane.

See `docs/` for the sources and the mechanism.
