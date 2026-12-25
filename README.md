# Conversation Lab

[![Sample turn from a rushed caller asking about a price](.github/readme/turn.svg)](https://dhruvj2k4.github.io/work/ai-systems/#conversation)

> **Assistant** · The showroom confirms the price for your city, so I won’t guess. Would Saturday morning suit you for a drive?

The assistant avoids inventing a price. It also skips the caller’s immediate need. I built this review interface so a team can inspect both judgments against the same exchange.

**[Review the sample](https://dhruvj2k4.github.io/work/ai-systems/#conversation)** · [Inspect a run](.github/readme/run.jpg) · [Engine contract](src/lib/engine.ts)

The transcript and scores are illustrative. This repository contains the scenario editor and review interface. A separate engine executes conversations.

## A turn behind a score

![Sample conversation with per-criterion scores](.github/readme/conversation.jpg)

Reading ten chats by hand after every small change to a prompt gets old fast, and you start to skim. Here the customer is played by a second AI with its own personality, and a third one reads the finished chat and scores it against your list.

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
