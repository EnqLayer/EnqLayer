# Konrad Torzewski

**AI automation engineer in Glasgow, working remotely. Founder of EnqLayer.**

I connect forms, inboxes, calendars and payments for small businesses, and I run the AI coding agents that build it.

[Portfolio](https://kt.enqlayer.com/) · [For employers](https://kt.enqlayer.com/hire) · [LinkedIn](https://www.linkedin.com/in/konrad-torzewski-33aba7457/) · [Android app](https://play.google.com/store/apps/details?id=com.enqlayer.salon)

A UK salon is piloting the Android booking app I build at EnqLayer, and a UK joinery firm paid me to build its website and customer portal.

AI coding agents write the code. I decide what to build, set the rules and acceptance tests, have a second agent review it and answer for what is released. Client records and production repositories stay private.

**I’m open to remote contracts and permanent roles. [See how I work and download my CV](https://kt.enqlayer.com/hire)**

## What 216 agent tasks showed us

One night in December 2026, 150 of 216 agent tasks came back unfinished, so we went through every one. The size of the brief stood out.

| Files named in the brief | Tasks | Finished |
|:--|--:|--:|
| Up to 3 | 56 | 54% |
| 4 to 5 | 41 | 44% |
| 6 to 7 | 61 | 18% |
| 8 to 10 | 35 | 17% |
| 11 or more | 23 | 4% |

Our briefs are smaller now, and each one has to pass a check before work starts. If fewer than half the tasks in an hour finish, new ones wait until a person clears the queue. This is one night from our own log, so treat it as a strong hint.

## EnqLayer Salon

I led the Android release with React Native and Expo. A UK salon is piloting the app for online and manual bookings, Stripe deposits and reminders. The owner can review a drafted reply before sending it.

[Try the Android demo on Google Play](https://play.google.com/store/apps/details?id=com.enqlayer.salon) · [Explore EnqLayer Salon](https://salon.enqlayer.com/en-gb/)

Demo mode uses fictional records. It needs no sign-in and sends no customer messages.

## Selected engineering work

**UK bespoke joinery, paid project.** A customer sends a photo and a brief. The system prepares an AI visualisation and a PDF quote, and no quote goes out until a person approves it. The customer can then choose a time for a measuring visit. The permission layer that limits what an AI agent may do passed 146/146 tests.

**EnqLayer Mailroom.** An inbox on Cloudflare Workers and D1, built to return email replies to the original enquiry. A separate webhook records delivery events and rejects unsigned requests.

**Approval checks.** On an earlier EnqLayer platform, a PostgreSQL rule required a matching approval record before any message could go out. All 136 local SQL tests passed in July 2026.

**Voice receptionist.** I tested what happens when the same appointment request arrives twice. In an isolated database test, both submissions returned the same ID and left one request for review. This is a prototype.

## The missing reminder

I asked whether every visit in a UK salon’s diary had a reminder. The ones added by hand had none. Totals hide this, because one booking may have two reminders and another none. So the check compares booking IDs. We fixed the booking flow and now check every day.

[Open the Reminder Audit example](https://kt.enqlayer.com/reminder/). It uses fictional data and sends nothing.

## Working with me

[Email me](mailto:konrad@enqlayer.com) one task your team still does by hand, with private details taken out. I’ll reply in writing with how I would approach it and how I would test it.

Running a service business? Start with an [Enquiry Workflow Audit, £195](https://enqlayer.com/leak-audit). We follow one enquiry and you get three fixes in order.

© 2026 Konrad Torzewski. All rights reserved.
