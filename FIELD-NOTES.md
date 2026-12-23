# Field notes

*The receipt for "Culture Is Architecture": what I tried from 17 to 23 June 2026, in the order I tried it, and where each attempt stopped. Quotes are verbatim from `intent-corpus.db` (my messages only; model replies are not stored there). All times UTC. Evidence is numbered at the bottom.*

## The complaint

17 June, 20:28, 78 minutes after the session opened on a link to Framer's agent announcement [1][2]:

> The problem is that when I go to new sessions, then they are very dumb. And this is a very different kind of a problem in the sense that we have to build an illusion of your sentience.

The rest of the message carries the detail: the brain expects that behavior "even if I don't assume you to be intelligent or sentient"; "not treating every time as a stranger" is what I cannot get from a system that is otherwise capable; and "none of the sessions can do that today."

The reply that night reframed it as an inference problem, not a memory problem. The reply is not in the corpus; `storyline-findings-v2.md` quotes it. The document written the next morning is: "A library stores information. A colleague infers meaning." [3]

## What I tried, in order

Five attempts in six days. Each one answered a question.

| Attempt | What it was | Question it answered | Where it stopped |
|---|---|---|---|
| The write-up, 18 June | Eight phase-2 documents plus an index: vision, radial depth, session problem, inference gap, agent evolution, Framer test case, abstraction language, open questions [3] | What is wrong? | Named the gap exactly. A description of a stranger is not a colleague in the room. |
| Recaps, 18 June | `fork-recap-intent-corpus-navigation.md`, written at 17:12 and read back by five fork sessions the same minute [4] | What did we do since the fork? | A recap knows only what its writer knew. On 23 June: "you've got a focused recap, but you didn't get the zoomed out, you don't have a zoomed out picture of the entire space" [5] |
| Narrative agent, 19 June | storyline-agent, completed on 19 June. Its own question: "What was it like to be this mind at this moment?" [6] | What was the arc? | It reads backwards. Asked for a story from 21 raw files: "I don't want summaries, man... I want to relive what happened." [7] It can excavate; it cannot say what comes next. |
| Cognitive cartographer, 21 June | Designed and dispatched for build the same morning. Reads session files, cuts them into thought episodes, writes the result into a Gingko tree [8] | Where did the thinking branch? | It gave a map of the past to look at. On 23 June: "we went into all this mathematical discussion, we were starting to designing the UI and everything. So, yeah, so this time we have to change." [9] |
| Narrative historian, 22 June | Designed in a pi-agent-designer consultation, not built: a child of storyline-agent and brain-explorer [10] | "What gets made here, why, and what does that tell us about where we're going?" | A historian of what got made, still the past. Culture arrived the next morning. |

22 June is the pivot. Between 16:23 and 16:26 the same text goes into five sessions: "Hey, we have done now too many sessions where we have designed agents..." What I want that afternoon is one level up: "I want to go one level higher in the ladder of abstraction." [11]

## The arrival

23 June, 17:07:59, session `019ef573`. Turn one is intent, plus a proposal to start a daily memory. Turn two, 17:08:44:

> Okay, so I have got one more concept now. It's not memory that we are building. You need a culture.

What culture means, same message: "unset customs, verbal laws in which human societies work"; "the brain very naturally expects this because this is the trust boundary level"; and once it is there, "the brain gets more comfortable in throwing its random ideas because now it knows that it gets it."

Three messages in under two minutes, then 22 minutes before the fourth. The session ran 40 of my messages and did not close until 10:30 the next morning. [12]

## What changed after

The frame moved from storing the past to predicting the next move, and the next day's work followed it.

- The same turn already has the first two units: "one is vocabulary... then these flows." The word expectation is not there; "expects" is. `PROVENANCE.md` records that the triad itself was the drafter's naming. [13]
- 17:09. I take it further: microcultures between agent groups, "information injectors" (web researcher, lego researcher, intel researcher, corpus consultant), an authority layer on top. [12]
- 18:40. "This is not just one idea which has suddenly popped in my mind. From last 3-4 days..." The storyline agent and brain explorer get told to work as peers, "like I talk to you." [14]
- 20:26 and 20:36. Four research dispatches go out on open-ended questions (culture-mechanisms, mechanism, usage, extraction), with one instruction: "Do not send any possible mechanisms... Present an open-ended question." [15]
- 20:35. The one-file version is rejected: "The philosophy was right, but the execution is very wrong. Like this one-file execution is not the correct way." [15]
- 24 June, 10:16. "The problem is not about writing. The problem never was about writing... time is not the unit. The number of sessions is." [16]
- 24 June. The research lands: culture as "a system of shared Bayesian priors" in the findings [17]. The mechanism folder brings stigmergy. That word described the inbox/outbox model in an 18 June task prompt; now it names the coordination layer. `PROVENANCE.md` calls it a layer folded in later.

## The numbers

`sqlite3 -readonly company/human/intent-corpus.db`, run 2026-12-23. My messages only.

| | |
|---|---|
| Days | 17–23 June 2026, seven |
| Sessions | 296 |
| Messages | 1,008 |
| Per day | 17: 65 · 18: 275 · 19: 72 · 20: 41 · 21: 186 · 22: 238 · 23: 131 |
| Heaviest | 18 June: 275 messages across 51 sessions. 22 June: 238 across 97. |
| Arrival session | 40 messages, 17:07:42 on 23 June to 10:30:51 on 24 June |

Two notes on the counts. On 23 June the corpus was 130 sessions and 3,278 messages, rebuilt that morning from 94 and 2,759 [18]. It has been rebuilt again since: 2,422 sessions and 11,015 messages, 24 May to 29 Sep 2026. And `messages` stores human messages; model replies are counted nowhere above.

## Evidence

1. 2026-06-17 20:28:51, session `019ed6fe-6414-71ec-bd11-bcdbc8991314`, turn 3. Session ran 19:10:56 to 18 June 05:39:56, 7 messages.
2. Same session, 19:11:27, turn 1: the Framer link.
3. `company/dormant/phase-2/`, eight documents plus `index.md`, all dated 18 June. `inference-gap.md` line 14. The model reply of 17 June is quoted in `company/workspace/culture-project/storyline-findings-v2.md`.
4. 2026-06-18 17:12:16, session `019edad8-b510-730e-b364-1c05eaf05c05`; `company/human/fork-recap-intent-corpus-navigation.md`; read at 17:12:43 by five sessions, e.g. `019ed97d-bd07-711b-a3a6-544eec918245`.
5. 2026-06-23 17:08:44, session `019ef573-b95a-71fd-b1a0-4c2e60963747`, turn 2.
6. `company/agents/storyline-agent/README.md` (19 June); completion at 2026-06-19 06:08:08, session `019ed97d-...`.
7. 2026-06-19 13:03:03, session `019edff4-eccc-790c-8aaf-6ec6ab47250b`.
8. 2026-06-21 10:20:11, session `019ee9b1-ea27-73a1-9769-381ffe3925d8`; build dispatch 10:39:51, `019ee9c3-eb38-75d1-9166-71e51537b4c4`; `company/agents/cognitive-cartographer/`.
9. 2026-06-23 17:07:59, session `019ef573-...`, turn 1.
10. `company/agents/pi-agent-designer/outbox/ow-92b28fc1-17d9-4399-8b4c-e4637e23a13a-result.md` (22 June); `company/Daily Update/brain-explorer/june/2026-06-22.md`.
11. 2026-06-22 16:23:57 to 16:25:58, six messages across five sessions: `019ef019-f834-...` (twice), `019ef026-df08-...`, `019ef0e3-753b-...`, `019ef16e-0ae5-...`, `019ef180-c5bd-...`.
12. 2026-06-23 17:07:59, 17:08:44, 17:09:42, session `019ef573-...`.
13. `PROVENANCE.md`, "What was machine"; 23 June 17:08:44 message.
14. 2026-06-23 18:40:31, session `019ef573-...`.
15. 2026-06-23 20:26:45, 20:35:38, 20:36:49, session `019ef573-...`.
16. 2026-06-24 10:16:14, session `019ef573-...`.
17. `company/workspace/culture-project/research/`: culture-mechanisms, mechanism, usage, extraction, index files dated 24 June; "a system of shared Bayesian priors" in `culture-mechanisms/index.md`; stigmergy in `mechanism/web-researcher.md`. Earlier mention: 2026-06-18 17:06:35, session `019edbb2-e77b-7248-ab5a-0ec72dc71559`.
18. `company/Daily Update/brain-explorer/june/2026-06-23.md`: "Storyline Intent Corpus rebuilt 94→130 sessions (2,759→3,278 messages)." Current totals and all counts above: `intent-corpus.db`, read 2026-12-23.
