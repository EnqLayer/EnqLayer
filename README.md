# Konrad Torzewski

**AI Automation & Implementation Engineer · Founder of EnqLayer · Glasgow, UK**

I build enquiry forms, quoting tools and booking systems for UK service businesses.

[Portfolio](https://kt.enqlayer.com/) · [LinkedIn](https://www.linkedin.com/in/konrad-torzewski-33aba7457/) · [Android app](https://play.google.com/store/apps/details?id=com.enqlayer.salon)

## Two bookings, two reminders. Which booking did we miss?

In this example, one appointment was booked online and the other was added by hand. Both are due a reminder. The schedule has two entries, but both belong to the online booking.

I found a gap in a UK salon’s reminder schedule while checking the diary. Confirmed appointments added by hand could be left out. We fixed the booking flow and added a daily check against confirmed appointments.

I added the duplicate to this fictional test to show why I compare booking IDs.

### Run the check

Save this as `reminders.py` and run `python reminders.py` with Python 3. It uses the standard library and sends nothing.

```python
from collections import Counter


def check(due, scheduled):
    expected = Counter(due)
    actual = Counter(scheduled)
    return dict(expected - actual), dict(actual - expected)


# One reminder per eligible booking in this time window.
due = ["W1", "M2"]  # W1 was booked online, M2 was added by hand
scheduled = ["W1", "W1"]

missing, extra = check(due, scheduled)
print("Missing", missing)
print("Extra", extra)

assert check(due, ["W1", "M2"]) == ({}, {})  # corrected schedule
assert check(["W1"], ["W1"]) == ({}, {})    # reminders off for M2
```

```text
Missing {'M2': 1}
Extra {'W1': 1}
```

Try switching reminders off for M2 while leaving it on the schedule. Change the last check to `assert check(["W1"], ["W1", "M2"]) == ({}, {"M2": 1})`. Now the same booking has an extra reminder.

This comparison assumes you already know which reminders are due. Run it for one reminder type and time window at a time. You need a separate delivery record to tell whether a message reached anyone.

## EnqLayer Salon

I led the Android release with React Native and Expo. A UK salon is piloting the app for online and manual bookings, Stripe deposits and reminders. The owner can review a drafted reply before sending it and follow the customer’s response in the same conversation.

[Try the Android demo on Google Play](https://play.google.com/store/apps/details?id=com.enqlayer.salon) · [Explore EnqLayer Salon](https://salon.enqlayer.com/en-gb/)

Demo mode uses fictional records. It needs no sign-in and sends no customer messages.

## Selected engineering work

**UK bespoke joinery.** A UK firm paid me to build its website and customer portal. A customer supplies a photo and a brief. The owner reviews a visual proposal and PDF quote. The customer can then choose a time for a measuring visit.

**EnqLayer Mailroom.** I used Cloudflare Workers and D1 to route email replies back to the original enquiry. A signed webhook records delivery events. I checked that the system rejected an unsigned request.

**Approval checks.** I built a PostgreSQL rule that requires a matching approval record before a drafted reply can go out. All 136 local SQL tests passed in July 2026.

**Voice receptionist.** I tested what happens when the same appointment request arrives twice. In an isolated database test, both submissions returned the same ID and left one request for review. This is a prototype.

## Working with me

I define the architecture and acceptance tests, direct AI coding agents and assign review separately. I check the rollback plan and verify the result after release. Client records and production repositories stay private.

[Email me](mailto:konrad@enqlayer.com) a fictional example of an enquiry, quote or booking your team has to check by hand. Please leave out personal details.

© 2026 Konrad Torzewski. All rights reserved.
