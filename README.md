<p><img src=".github/readme/banner.svg" width="100%" alt="bot-conversation-lab, with two sides of a chat drawn out of the project's own code"></p>

Before a chatbot talks to real people, let it talk to pretend ones. You write the bot, a few customer personalities and what a good chat looks like. The lab plays out the conversations and scores each one.

[How it works](#how-it-works) &nbsp; [Run it](#run-it) &nbsp; [What's missing](#what-it-cant-do-yet)

**May 2026: used by me and my team.** This repo is the control room. The engine that runs the bots isn't in it.

<p><img src=".github/readme/conversation.jpg" width="100%" alt="One finished conversation between a bot and a pretend customer, with three scores at the top"></p>

<p><sub>The real screen, showing a conversation I made up. The scores in it are samples too.</sub></p>

## How it works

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

## What it can't do yet

- **It can't play a conversation by itself**, because the engine isn't here.
- The judge is an AI, so a score is an opinion. Read a few chats yourself before you trust the numbers.
- There are no automated tests.
- The app calls itself "Ramayana" on screen, its first name.

The screens were built with [Lovable](https://lovable.dev/), an AI app builder.

There's no licence file yet, so please ask before you reuse any of it.

---

More by dhruv: [squadwriter](https://github.com/DhruvJ2k4/squadwriter) is where the prompts get written, and [KnowledgeGraph-RAG](https://github.com/DhruvJ2k4/KnowledgeGraph-RAG) answers questions about your PDFs.
