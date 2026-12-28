<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/ship-log-phone.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/ship-log.png">
  <source media="(max-width: 600px)" srcset="assets/ship-log-phone.webp">
  <img src="assets/ship-log.webp" width="100%" alt="150 production releases in three days, 26 to 28 December 2026: 95 database, 38 app and website, 17 server code. Each database release was rehearsed on production, then rolled back, before it went live. None undone. Built by AI coding agents I direct.">
</picture>

**I run AI coding agents, measure how well they do and answer for what they ship.** Founder of EnqLayer in Glasgow, working remotely.

[For employers and clients](https://kt.enqlayer.com/hire) · [LinkedIn](https://www.linkedin.com/in/konrad-torzewski-33aba7457/) · [Android app](https://play.google.com/store/apps/details?id=com.enqlayer.salon)

AI coding agents write the code. I decide what to build, set the rules and acceptance tests, have a second agent review it and answer for what is released. Client records and production repositories stay private.

## Ask my CV

My CV is also an MCP server. Connect it to Claude or another assistant that takes remote MCP servers, paste a job ad and see what I have evidence for and what I don't.

```
claude mcp add --transport http konrad https://kt.enqlayer.com/mcp
```

No assistant to hand? [Check me against your job ad](https://kt.enqlayer.com/hire#check) in the browser.

## One day of my agents

<picture>
  <source media="(max-width: 600px)" srcset="assets/agent-day-phone.webp">
  <img src="assets/agent-day.webp" width="100%" alt="One day of my AI agents, 27 to 28 December 2026: 120 tasks, 591 agent runs, 197 of them reviews by a different agent, 79 tasks stopped for a decision, 51 in production.">
</picture>

Every line is one task from the queue log. 79 of 120 tasks stopped for a decision instead of guessing, and 51 were in production by the end. The gap is real: the computer ran out of memory and the work stood for 85 minutes. [Play the day](https://kt.enqlayer.com/hire#day)

## How the system works

| Question | Answer |
|:--|:--|
| What starts an agent? | A task card: goal, input files, limits and an acceptance test. The queue starts it when there is free memory and, on paid APIs, money left in the day's budget. |
| Who checks the work? | A different agent. Each database release is then rehearsed on production and rolled back before it goes live. |
| What needs my yes? | Payments, first contact with companies, new accounts, store releases and deletions. One agent can inform another, but its message never counts as approval. |
| What does it remember? | A register of checked facts that every session reads first. A report that calls something missing when we have it gets rejected. |
| Who does what? | Four AI teams (product, marketing, film, web) on Claude Code and Codex, with one plan and more than 60 skills we wrote ourselves. |

## Evidence

| Proof | Number |
|:--|:--|
| Android booking app, public on Google Play in the UK, in pilot with a salon | since December 2026 |
| Database releases from 26 to 28 December 2026, each rehearsed on production first | 95, none undone |
| Permission layer for an AI agent, paying UK joinery client | 146 of 146 tests, local replica |
| Release gate (LLM evals) for our Claude website chat, 24 December 2026 | two versions stopped, third passed 7 of 7 |
| Release check for our web pages | an outside agent broke the first two versions; the third stops 11 of 11 bad cases and passes 13 of 13 good ones |
| Document assistant on my own PC, invented documents | 37 of 40 simple questions right, 10 of 24 hard ones |

## What one bad night showed us

On 17 December 2026, 150 of 216 agent tasks came back unfinished. We had every one read and sorted by its main cause. **About four in ten could have been caught before the agent started.** So we built a check that reads the brief first, and a brake: when fewer than half the tasks in an hour finish, the queue stops until a person clears it.

<details>
<summary>The causes, counted</summary>

| Main cause, first reviewer | Tasks |
|:--|--:|
| The brief contradicted itself or left something out | 31 |
| It asked for proof that could not exist | 18 |
| A file it relied on had changed | 13 |
| It needed a tool we had switched off | 9 |
| **Visible before the start** | **71** |
| The reviewer found a bug in the code | 33 |
| The task was too big to finish | 13 |
| The fix was saved in the wrong place | 13 |
| The report did not match the work | 13 |
| Research with no clear finish line, or unclear | 7 |

One AI reviewer sorted all 150 and put 71 in the first group. A second, who had not seen the result, agreed on 33 of a random 40 and would put it nearer 60. That is why I say about four in ten.

</details>

## Work

**EnqLayer Salon.** I led the Android release with React Native and Expo. A UK salon is piloting the app for online and manual bookings, Stripe deposits and reminders. The owner reviews a drafted reply before it goes. Since 28 December 2026 our two test salons also have rules for what happens after an event, procedures the owner approves and a history of who approved each reply. The database accepts no rule that would message a client. [Try the demo](https://play.google.com/store/apps/details?id=com.enqlayer.salon) (fictional records, no sign in, no messages sent).

**UK joinery firm, paying client.** A customer sends a photo and a brief. The system prepares an AI visualisation and a PDF quote, and no quote goes out until a person approves it.

**Email.** Our inbox is [cf-mailroom](https://github.com/wong2/cf-mailroom), an open source project by wong2 that I run on Cloudflare Workers and D1. A delivery webhook, built separately, records delivery events for the emails we send and rejects unsigned requests.

**The missing reminder.** I asked for a reminder for one client and found that visits added by hand got none. Totals hide this, so the check compares booking IDs. [Reminder Audit example](https://kt.enqlayer.com/reminder/) (fictional data).

## Working with me

[Email me](mailto:konrad@enqlayer.com) one task your team still does by hand, with private details taken out. I reply in writing with how I would approach it and how I would test it. Every build is priced on its own: a fixed scope and a fixed price in writing before work starts.

© 2026 Konrad Torzewski. All rights reserved.
