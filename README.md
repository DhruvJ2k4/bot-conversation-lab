# Conversation Lab

I built a **two-agent harness to test how a voice agent handles a call**. One agent plays the caller. The other takes the call. A separate judge evaluates the conversation against a rubric and explains each score.

[![A hesitant lead asks for Monday. The agent explains the deadline and asks for consent.](.github/readme/booking.jpg)](https://dhruvj2k4.github.io/work/conversation-lab/)

**[Replay the call](https://dhruvj2k4.github.io/work/conversation-lab/)** · [Inspect a run](.github/readme/run.jpg) · [Engine contract](src/lib/engine.ts)

## The offer ends on Friday

[Try four leads](https://dhruvj2k4.github.io/work/conversation-lab/#conversation). The first is ready to book. Another asks about Monday. A third is in a meeting, and the fourth asks never to be called again.

A short explanation of the deadline can help the second person. The third needs a callback. For the last person, I’d check that the system actually recorded the opt-out. Each example pairs the disposition with one of the judge’s criteria.

This repository contains the scenario editor and review client. A separate service runs the conversations. The client tracks turn order, speakers, per-turn latency when supplied, the judge’s rationale and the raw output. The portfolio examples use illustrative exchanges and judgments.

## A second test for the same reply

[![Sample turn from a caller who has two minutes to get a quote](.github/readme/turn.svg)](https://dhruvj2k4.github.io/work/conversation-lab/#conversation)

> **Assistant** · The showroom confirms the price for your city, so I won’t guess. Would Saturday morning suit you for a drive?

The answer avoids inventing a price. The caller still has two minutes and needs a quote. I score factual accuracy and usefulness separately so I can see which one needs attention.

## A turn behind a score

![Sample conversation with per-criterion scores](.github/readme/conversation.jpg)

I can hold the persona, seed and test case steady, then compare the results across agent versions. When a score changes, I can open the conversation that produced it.

<p><img src=".github/readme/how.svg" width="100%" alt="A bot prompt, a customer prompt with a persona and test case, and a judge prompt go in. The engine runs a full conversation and returns a score per factor with the judge's reason"></p>

A **run** is every test case played against one version of the bot. Each score comes with the judge's reason, so you can disagree with it.

| Read first | What's in it |
|---|---|
| [`runs.new.tsx`](src/routes/_authenticated.runs.new.tsx) | Setting up a run: bot, customers, test cases, judge |
| [`runs.$id_.conversations.$convId.tsx`](src/routes/_authenticated.runs.%24id_.conversations.%24convId.tsx) | The conversation screen above |
| [`src/lib/engine.ts`](src/lib/engine.ts) | The two calls the lab makes to the engine |

<details>
<summary>What a run looks like</summary>
<br>
<p><img src=".github/readme/run.jpg" width="100%" alt="A run with several conversations and their scores. Sample data"></p>
</details>

## Run it

You need [Bun](https://bun.sh/) and a free [Supabase](https://supabase.com/) project.

```bash
git clone https://github.com/DhruvJ2k4/bot-conversation-lab.git
cd bot-conversation-lab
bun install
bun run dev
```

1. Run the two files in [`supabase/migrations`](supabase/migrations) in your Supabase SQL editor.
2. Put your own project's address and public key in `.env`. The ones in the repo point at mine.
3. Open the address it prints and make an account. You can write prompts, personas and test cases straight away.

To play conversations you also need an engine. It's any small server that answers these:

| Call | What it should do |
|---|---|
| `GET /health` | Answer OK, so the light at the top turns green |
| `POST /runs` with `{ "run_id": "..." }` | Play the run, and write each turn and score into Supabase |
| `GET /runs/<id>/export.csv` | Return the run as a spreadsheet |

New turns show up on screen as they're written.

## Review practice

Read the underlying turn before accepting an automated judgment. Compare a sample of decisions with human reviewers and record disagreements by criterion.

The original UI uses the name “Ramayana.” The screens were built with [Lovable](https://lovable.dev/). Please ask before reusing this code.
