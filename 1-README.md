# FreshCart: manual QA portfolio

I built FreshCart, a React shopping app, and then tested it the way a tester would instead of the way the person who wrote it would. This repo is what came out: 60 test cases and 13 bug reports for defects I reproduced on the live site.

- **Live app:** https://12345-hue.github.io/e-commerce/
- **Source code:** https://github.com/12345-hue/e-commerce
- **Tested:** 10 December 2026, Chrome 159 on desktop (1280x720) and Chrome mobile emulation (390x844)

## How to read this

| File | What it is |
| --- | --- |
| [test-cases.md](test-cases.md) | 60 test cases grouped by area (home, search, sort, product detail, cart, checkout, responsive, auth), each with steps, the expected result and what actually happened |
| [bug-reports.md](bug-reports.md) | 13 bugs, worst first, each with severity, steps to reproduce, expected vs actual, a screenshot, what I think is causing it and a suggested fix |
| [evidence/](evidence/) | Screenshots taken during the pass |

If you have two minutes, read the bug reports. If you want to see how I decide what to test, read the test cases.

## What I found

60 cases: 41 passed, 18 failed, 1 not run. 13 bugs: 1 critical, 3 high, 4 medium, 5 low.

The four that matter most:

1. **The product page is blank for every product.** Click any card, or open any product link directly, and the whole app goes white. That kills the main path to buying anything.
2. **Online payment never leaves the page.** You fill the shipping form, hit "Proceed to Payment", and nothing happens.
3. **Cash orders go through but the app doesn't move.** The order is created on the server, and the user is left on the checkout form with no confirmation.
4. **Search only searches the page you're on.** Five laptops in the catalog, one result for "Laptop". Five shawls, zero results for "Shawl" when you're on page 2.

Bugs 1 to 3 turn out to be the same mistake in three places: the code checks `res.statusText` against `"OK"` or `"Created"`, and that string is empty over HTTP/2, so the success branch never runs. Finding that took reading the network tab, not just the screen, and it is the kind of thing I want a bug report to hand a developer.

## How I test

I walk the happy path first, then break it on purpose: empty cart, empty form, junk in the phone field, a search term that doesn't exist, a refresh in the middle of a flow. When something looks wrong I check whether it is the UI or the response before I write it up. One bug per report, with the steps, the expected result, the actual result and a screenshot. I also run the checkout at 390px wide, because layout bugs are cheap to catch and expensive to explain to a customer.

## What I'd test next

- The same flows in Firefox and Safari, and on a real iPhone and Android device instead of emulation.
- What the app does when the API is slow, returns 500, or the network drops. I only tested against a healthy backend.
- A full accessibility pass with a screen reader. I found unnamed icon buttons but did not audit keyboard order or contrast.
- The card payment success path with a test card. I stopped at the redirect, because the redirect is broken.
- Tablet widths. I checked 390px and desktop, nothing in between.

## Honest note

I wrote this app, so I know where the bodies are buried. That cuts both ways: I found bugs a fresh tester might not connect to the code, and I probably missed things I never thought to question. Every bug report here is reproduced on the live build, and each one has a screenshot in [evidence/](evidence/).

I ran the pass myself. The write-ups, the reproduction steps and the screenshots were prepared with an AI assistant working alongside me.
