<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 600px)" srcset="assets/ship-log-5-days-phone.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/ship-log-5-days.png">
  <source media="(max-width: 600px)" srcset="assets/ship-log-5-days-phone.webp">
  <img src="assets/ship-log-5-days.webp" width="100%" alt="217 production releases in five days, 26 to 30 December 2026: 146 database, 50 app and website, 21 server code. Each database release was rehearsed on production, then rolled back, before it went live. None undone. Built by AI coding agents I direct.">
</picture>

**I run AI coding agents, measure how well they do and answer for what they ship.** Founder of EnqLayer in Glasgow. Open to remote contracts and permanent roles.

[Hiring an engineer?](https://kt.enqlayer.com/hire) · [Need a quote workflow?](https://kt.enqlayer.com/projects/joinery-enquiries) · [Android app](https://play.google.com/store/apps/details?id=com.enqlayer.salon)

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
  <img src="assets/agent-day.webp" width="100%" alt="One day of my AI agents, 27 to 28 December 2026: 120 tasks, 591 agent runs, 197 of them reviews by a different agent, 79 tasks stopped for a decision, 51 in production, 30 did both.">
</picture>

Every line is one task from the queue log. 79 of 120 tasks stopped for a decision instead of guessing, 51 were in production by the end, and 30 did both. The gap is real: the computer ran out of memory and the work stood for 85 minutes.

[Play the day](https://kt.enqlayer.com/hire#day) · [What I did when it ran out of memory](https://kt.enqlayer.com/projects/running-ai-agents#sixteen-agents)

## How the system works

| Question | Answer |
|:--|:--|
| What starts an agent? | A task card: goal, input files, limits and an acceptance test. The queue starts it when there is free memory and, on paid APIs, money left in the day's budget. |
| Who checks the work? | A different agent. Each database release is then rehearsed on production and rolled back before it goes live. |
| What needs my yes? | Payments, first contact with companies, new accounts, store releases and deletions. One agent can inform another, but its message never counts as approval. |
| How is work handed over? | The task card records what changed, what the reviewer found and what is waiting for a decision, so the next agent can pick it up. |
| What does it remember? | A register of checked facts that every session reads first. A report that calls something missing when we have it gets rejected. |
| Who does what? | Four AI teams (product, marketing, film, web) on Claude Code and Codex, with one plan and more than 60 skills we wrote ourselves. |

## Evidence

| Proof | Number |
|:--|:--|
| Android booking app, public on Google Play in the UK, in pilot with a salon | since December 2026 |
| Production releases from 26 to 30 December 2026, every database release rehearsed on production first | 217, none undone |
| Agent tasks accepted by a separate AI reviewer: one bad night, then three days after we rebuilt the queue (different tasks, several changes at once) | 66 of 216, then 154 of 254 |
| Requests the app's home screen makes in its first 90 seconds, counted at phone size in one test salon; the fix is on in our two test salons so far | 290, now 132 |
| Permission layer for an AI agent, paying UK joinery client | full test suite passed, local replica |
| Release gate (LLM evals) for our Claude website chat, 24 December 2026 | two versions stopped, third passed 7 of 7 |
| Release check for our web pages | an outside agent broke the first two versions; the third, on its own test list, stops 11 of 11 bad cases and passes 13 of 13 good ones |
| Document assistant on my own PC, invented documents | 37 of 40 simple questions right, 10 of 24 hard ones |

## One bad night, and what we changed

<picture>
  <source media="(max-width: 600px)" srcset="assets/before-after-phone.webp">
  <img src="assets/before-after.webp" width="100%" alt="Accepted by a separate AI reviewer: 66 of 216 tasks on 17 December, 154 of 254 tasks from 27 to 30 December.">
</picture>

In the night of 16 to 17 December 2026 a separate AI reviewer accepted 66 of 216 agent tasks. We had the other 150 read and sorted by main cause. **About four in ten could have been caught before the agent started.** So we built a check that reads the brief first, and a brake: when fewer than half the tasks in an hour finish, the queue stops until a person clears it. Then we rebuilt the queue.

From 27 to 30 December the reviewer accepted 154 of 254. The tasks were different and several things changed at once, so this shows a direction. It does not prove which change did the work.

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

One AI reviewer sorted all 150 and put 71 in the first group. A second AI reviewer, which had not seen that result, agreed on 33 of a random 40 and would put the total nearer 60 than 71. That is why I say about four in ten.

</details>

## Work

<picture>
  <source media="(max-width: 600px)" srcset="assets/work-phone.webp">
  <img src="assets/work.webp" width="100%" alt="Three things we designed and built: the enqlayer.com home page, the salon site and a 25-second film in which a made-up customer waits four days for a price.">
</picture>

**EnqLayer Salon.** I led the Android release with React Native and Expo. A UK salon is piloting the app for online and manual bookings, Stripe deposits and reminders. The owner reviews a drafted reply before it goes. In late December 2026 our two test salons also got drafts in the salon's own tone, rules for what happens after an event, procedures the owner approves and can export as a SKILL.md file, one search across clients, their visits and the messages they send, and a history of who approved each reply. The database accepts no rule that would message a client. [Try the demo](https://play.google.com/store/apps/details?id=com.enqlayer.salon) (fictional records, no sign in, no messages sent).

**UK joinery firm, paying client.** A customer sends a photo and a brief. The system prepares an AI visualisation and a PDF quote. A person checks the details and decides what goes out.

**Websites and a film.** [enqlayer.com](https://enqlayer.com), the [salon site](https://salon.enqlayer.com) and [kt.enqlayer.com](https://kt.enqlayer.com) were designed and built the same way: agents write, I decide and test. We also made a [25-second film](https://enqlayer.com/leak-audit#sample) in which a made-up customer waits four days for a price.

**Email.** Our inbox is [cf-mailroom](https://github.com/wong2/cf-mailroom), an open source project by wong2 that I run on Cloudflare Workers and D1. A delivery webhook, built separately, records delivery events for the emails we send and rejects unsigned requests.

**The missing reminder.** I asked for a reminder for one client, and it turned out that visits added by hand got none. We fixed that and now check every day. Totals hide this kind of gap, so the check compares booking IDs. [Reminder Audit example](https://kt.enqlayer.com/reminder/) (fictional data).

## Working with me

[Email me](mailto:konrad@enqlayer.com) one task your team still does by hand, with names and contact details taken out. I reply in writing with what is missing, what I would automate and what I would leave for you to approve. Every build is priced on its own: a fixed scope and a fixed price in writing before work starts.

© 2026 Konrad Torzewski. All rights reserved.
