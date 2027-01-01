# Can one app run a doctor's whole night shift?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/banner-dark.svg">
  <img alt="By hand, every patient meant 3 bits of paperwork: the triage note, the bill, and what I was owed. With NightDoc it is 2 screenshots: the booking and the bill." src="figures/banner-light.svg" width="100%">
</picture>

**That's why I built NightDoc. Share a screenshot, and it does the paperwork, from the first message to the final pay.**

A one-minute demo, with sound (made-up patients):

https://github.com/user-attachments/assets/712607b9-eee6-48e2-b075-12757b9b8846

*By Arjun Srikanth, GP registrar (family medicine trainee) and mathematician. Built with Claude Code.*

## Why I built it

I was the only doctor on after-hours home visits. Every patient arrived as a message on my phone, and I did the paperwork in a car at night. The medicine was fine. The paperwork wasn't.

## How it works

### Before the visit

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/before-visit-dark.svg">
  <img alt="Three drawings of the app. 1: a booking message from reception is shared to NightDoc. 2: a draft triage note with four answers, ready to check and copy. 3: a list of tonight’s patients and what is left to do for each." src="figures/before-visit-light.svg" width="100%">
</picture>

I share a screenshot of the message from any app. One AI call reads it and drafts the triage note, and I check the draft before using it. Each patient moves from triaged to seen to billed, so nobody gets missed.

### After the visit

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/after-visit-dark.svg">
  <img alt="Three drawings of the app. 4: a billing screenshot is read and added. 5: a receipt for the night with take-home pay. 6: every shift, with what has been paid and what is still owed." src="figures/after-visit-light.svg" width="100%">
</picture>

I share the billing screenshot and it adds up the amounts. When the shift ends, it makes a receipt, works out my take-home pay, and keeps track of what I'm still owed.

## What made it work on a real shift

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/choices-dark.svg">
  <img alt="Four choices. It never loses a screenshot. One AI call does two jobs. It says when it cannot read the message. A doctor checks everything." src="figures/choices-light.svg" width="100%">
</picture>

## How far you can trust it

- It was built for my own shifts, and tested by me.
- I checked the outputs by hand but didn't publish a score, so I can't give you an accuracy number.
- The screenshot is sent to an AI provider to be read. That's why I built [ScrubShot](https://github.com/arj10009/scrubshot), which hides personal details on the phone first. It's a separate app for now.
- The screenshots I used only showed clinical details. Patients' names and other identifying details were never in them.
- It's not on the App Store. It runs on iPhone through Apple's TestFlight.

## Built with

SwiftUI, an iOS share extension, Apple's Vision text recognition and the OpenAI API (GPT-5.1).

The code isn't public. I'm happy to walk through it.

<sub>The patients, answers and pay in the demo and pictures are made up, and the demo's AI answers are samples. Not a medical device.</sub>
