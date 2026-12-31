# Can one app run a doctor's whole night shift?

**That's why I built NightDoc. Share a screenshot, and it does the paperwork, from the first message to the final pay.**

A one-minute demo, with sound (made-up patients):



https://github.com/user-attachments/assets/712607b9-eee6-48e2-b075-12757b9b8846



*By Arjun Srikanth, GP registrar (family medicine trainee) and mathematician. Built with Claude Code.*

## Why I built it

I was the only doctor on after-hours home visits. Every patient arrived as a message on my phone. For each one I had to write up the triage, see them, bill the visit, and keep track of what I was owed, usually in a car at night.

The medicine was the easy part to keep track of. The paperwork wasn't.

## How it works

1. **A booking arrives.** I share a screenshot of the message to NightDoc from any app.
2. **It drafts the triage note.** One AI call reads the picture, works out whether it's a booking or a bill, and pulls out the details. I check the draft and edit it before using it.
3. **I see the patient.** Each one moves from triaged to seen to billed, so nobody gets missed.
4. **I share the billing screenshot.** It reads the amounts and adds them to the shift.
5. **The shift ends.** It makes a receipt, works out my take-home pay, and keeps track of what's still owed.

## What made it work on a real shift

- **It never loses a screenshot.** The picture is saved before anything is sent, so if the signal drops it tries again.
- **One AI call does two jobs.** The same call decides what the screenshot is and reads it, which keeps it quick.
- **The answer has a fixed shape.** The AI has to fill in set fields. If it can't read the message, it says so and doesn't guess.
- **A doctor checks everything.** I checked every output by hand over months of shifts, to see if it was accurate enough to automate.

## How far you can trust it

- It was built for my own shifts, and tested by me.
- I checked the outputs by hand but didn't publish a score, so I can't give you an accuracy number.
- The screenshot is sent to an AI provider to be read. That's why I built [ScrubShot](https://github.com/arj10009/scrubshot), which hides personal details on the phone first. It's a separate app for now.
- It's not on the App Store. It runs on iPhone through Apple's TestFlight.

## Built with

SwiftUI, an iOS share extension, Apple's Vision text recognition and the OpenAI API (GPT-5.1).

The code isn't public. I'm happy to walk through it.

<sub>The patients, answers and pay in the demo are made up, and its AI answers are samples. Not a medical device.</sub>
