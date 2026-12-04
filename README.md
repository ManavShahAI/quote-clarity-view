# Quote Clarity View

A clickable prototype that helps homeowners understand a home-interior quote before they pay for it.

**Live demo:** https://<your-username>.github.io/quote-clarity-view/ (best viewed on a phone)

> Prototype built for a product case exercise. All figures are a made-up sample quote, not real pricing.

## The problem

I spoke to 9 homeowners who had recently got an interiors or renovation quote. Most were fine with paying for the work. What made them hesitate was not being able to tell what the quote would turn into after they paid: what was fixed, what could change, and what was missing.

Typical things I heard: a single total with no breakdown, quotes that couldn't be compared like for like, material terms they couldn't judge, and worry that the price would move after measurement.

## The idea

Show customers three things on every quote, before they commit:

- **Fixed:** the price won't change.
- **May change:** it could move, with a plain reason and an expected range.
- **Not included:** shown separately, with a rough budget, so nothing is a surprise.

## What the prototype shows

| Tab | What it does |
|---|---|
| Summary | Quote total, a likely final price range, and how much is fixed vs may change |
| Lines | Every line item with its tag |
| Line detail | Tap any line to see why it may change, exact specs, and a plain-language explainer |
| What if | Switch finishes or hardware and watch the total and range update instantly |
| Share | Send the same page to family, who can ask questions on any line |

## Metrics I would track

- **Primary:** quote-to-booking rate within 30 days
- **Secondary:** share of customers who open the view, share rate, time from quote to booking
- **Guardrails:** post-booking price variance, change-order disputes, cancellations

## Tech

A single static `index.html` with plain HTML, CSS and JavaScript. No build step, no dependencies. Open the file in any browser to run it.

## Status

A prototype of the main flow, built to test the idea. It is not connected to any real quote data.
