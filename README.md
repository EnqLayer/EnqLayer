<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/profile-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/profile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-dark.webp">
  <img src="assets/profile-light.webp" width="838" height="210" alt="Konrad Torzewski, AI automation engineer. One yes before anything goes out.">
</picture>

**I run AI coding agents, measure how well they do and answer for what they ship.** Founder of EnqLayer in Glasgow, working remotely.

[For employers and clients](https://kt.enqlayer.com/hire) · [LinkedIn](https://www.linkedin.com/in/konrad-torzewski-33aba7457/) · [Android app](https://play.google.com/store/apps/details?id=com.enqlayer.salon)

## What you can check

| Proof | Number |
|:--|:--|
| Android booking app, public on Google Play, in pilot with a UK salon | since December 2026 |
| Permission layer for an AI agent, paid UK joinery project | 146 of 146 tests, local replica |
| Release gate for our Claude website chat, 24 December 2026 | two versions stopped, third passed 7 of 7 |
| Unfinished agent tasks sorted by cause after one bad night | 150 |

AI coding agents write the code. I decide what to build, set the rules and acceptance tests, have a second agent review it and answer for what is released. Client records and production repositories stay private.

## What one bad night showed us

One night in December 2026, 150 of 216 agent tasks came back unfinished. We had every one read and sorted by its main cause. **About four in ten could have been caught before the agent started.**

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

So we built a check that reads the brief first, and a brake: when fewer than half the tasks in an hour finish, the queue stops until a person clears it.

One AI reviewer sorted all 150 and put 71 in the first group. A second, who had not seen the result, agreed on 33 of a random 40 and would put it nearer 60. That is why I say about four in ten.

## Work

**EnqLayer Salon.** I led the Android release with React Native and Expo. A UK salon is piloting the app for online and manual bookings, Stripe deposits and reminders. The owner reviews a drafted reply before it goes. [Try the demo](https://play.google.com/store/apps/details?id=com.enqlayer.salon) (fictional records, no sign in, no messages sent).

**UK joinery firm, paid project.** A customer sends a photo and a brief. The system prepares an AI visualisation and a PDF quote, and no quote goes out until a person approves it.

**Approval checks.** On an earlier EnqLayer platform, a PostgreSQL rule required a matching approval record before any message could go out. All 136 local SQL tests passed in July 2026.

**Email.** Our inbox is [cf-mailroom](https://github.com/wong2/cf-mailroom), an open source project by wong2 that I run on Cloudflare Workers and D1. A delivery webhook, built separately, records what happened to each email and rejects unsigned requests.

**The missing reminder.** I asked for a reminder for one client and found that visits added by hand got none. Totals hide this, so the check compares booking IDs. [Reminder Audit example](https://kt.enqlayer.com/reminder/) (fictional data).

## Working with me

[Email me](mailto:konrad@enqlayer.com) one task your team still does by hand, with private details taken out. I reply in writing with how I would approach it and how I would test it. Every build is priced on its own: a fixed scope and a fixed price in writing before work starts.

© 2026 Konrad Torzewski. All rights reserved.
