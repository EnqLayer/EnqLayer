# Konrad Torzewski

**AI Automation & Implementation Engineer · Founder of EnqLayer · Glasgow, UK**

I build enquiry forms, quoting tools and booking systems for UK service businesses.

[Portfolio](https://kt.enqlayer.com/) · [LinkedIn](https://www.linkedin.com/in/konrad-torzewski-33aba7457/) · [Android app](https://play.google.com/store/apps/details?id=com.enqlayer.salon)

A UK salon is piloting my Android booking app, and a UK joinery firm paid me to build its website and customer portal.

AI coding agents write the code. I decide what to build, set the acceptance tests, have a second agent review it, release it and answer for what happens next. Client records and production repositories stay private.

**[Try the examples and see how I can help](https://kt.enqlayer.com/)**

## EnqLayer Salon

I led the Android release with React Native and Expo. A UK salon is piloting the app for online and manual bookings, Stripe deposits and reminders. The owner can review a drafted reply before sending it.

[Try the Android demo on Google Play](https://play.google.com/store/apps/details?id=com.enqlayer.salon) · [Explore EnqLayer Salon](https://salon.enqlayer.com/en-gb/)

Demo mode uses fictional records. It needs no sign-in and sends no customer messages.

## Selected engineering work

**UK bespoke joinery.** A UK firm paid me to build its website and customer portal. A customer supplies a photo and a brief. The owner reviews a visual proposal and PDF quote. The customer can then choose a time for a measuring visit.

**EnqLayer Mailroom.** I used Cloudflare Workers and D1 to route email replies back to the original enquiry. A signed webhook records delivery events. I checked that the system rejected an unsigned request.

**Approval checks.** I built a PostgreSQL rule that requires a matching approval record before a drafted reply can go out. All 136 local SQL tests passed in July 2026.

**Voice receptionist.** I tested what happens when the same appointment request arrives twice. In an isolated database test, both submissions returned the same ID and left one request for review. This is a prototype.

## How I found the missing reminder

While checking a UK salon’s diary I saw that confirmed appointments added by hand could be left out of the reminder schedule. The totals can still look right: one booking may have two reminders and another none. So I compare booking IDs, not counts. We fixed the booking flow and added a daily check.

[Open the Reminder Audit example](https://kt.enqlayer.com/reminder/). It uses fictional data and sends nothing.

## Working with me

[Email me](mailto:konrad@enqlayer.com) a fictional example of an enquiry, quote or booking your team has to check by hand. Please leave out personal details.

© 2026 Konrad Torzewski. All rights reserved.
