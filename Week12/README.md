# Week 12 — Derby for iPhone, first mockup

Homework: [Week 12 Final Project Workshop 2](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/12_workshop.md#homework-week12) — keep working on the final, say how you'll track it, and put a link on the wiki.

This week is also a catch-up, written on Thursday, Dec 3, 2026, after Week 12's due date (Thursday, Nov 19). I built the first SwiftUI mockup of Derby for iPhone: three screens (Tracks, one track, and a receipt) with made-up sample data, matching the Mac app's horses, silk colors, and fonts. That mockup was committed the same day. For presenting this week in class, I also made an interactive web demo that walks through how the full flow is supposed to work — including pairing with a Mac, a Your-turn buzz, and hiding chat names — without claiming those pieces are already built in the Swift app.

## Interactive presentation demo

Open this in a browser to walk through the flow on a phone-sized screen:

- **In this repo:** [`demo/index.html`](./demo/index.html) (open the file directly in a browser; no build step)
- **Online preview** (GitHub Pages is not enabled on this repo): [htmlpreview.github.io](https://htmlpreview.github.io/?https://github.com/cvd9683-gif/molab-2026-itp-cathy/blob/main/Week12/demo/index.html)

The demo is a presentation stand-in for the SwiftUI mockup. It uses the same colors, turf lanes, horse drawing, silk colors, type, and the same four sample tracks plus receipt. Controls under the phone let me show pairing, a simulated ntfy buzz, track states, and hidden chat names. Those controls are labeled as presentation tools — pairing, the live relay, and ntfy are **not** built in the Swift app yet.

## Where the native SwiftUI mockup lives

The Xcode project is not copied into this folder. It lives here:

https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone

The first mockup commit is [ce30d72](https://github.com/cvd9683-gif/creative-tools/commit/ce30d72) (Thursday, Dec 3, 2026, 1:42 PM ET): "Derby for iPhone: first mockup (SwiftUI, made-up data, view-only)."

The default `main` branch of that repo does not contain `ai-companion/` yet, so the link has to target the branch `claude/vibrant-pasteur-hbap0m`.

## What's built right now (SwiftUI)

A native SwiftUI iPhone app (`Derby.xcodeproj`), iOS 17+, bundle ID `edu.nyu.itp.derby`, version 0.1. View-only, with hardcoded sample data from `SampleData.swift` (the made-up "gig poster" session from the Derby PRD). A "Made-up data" strip is on every screen. The UI can say "Linked to your Mac," but it is not actually paired.

Three screens:

1. **Tracks** — one lane per chat. The horse's spot shows the state: gate = idle, mid-track = working (it gallops), finish with the lit yellow bulb = your turn. An icon shows where the chat lives (Terminal, Mac app, or browser).
2. **One track** — state, where it lives, and Claude's checklist.
3. **Receipt** — read-only: one bar, one sentence, one prompt to try.

The horse drawing is copied from the Mac app so both match. The fonts are copies of the Derby design system (Atkinson Hyperlegible, Big Shoulders, Shantell Sans).

Screenshots from that mockup:

![Tracks](./screenshots/01-tracks.png)

![One track open](./screenshots/02-track-open.png)

![Receipt](./screenshots/03-receipt.png)

## What's not built yet in Swift

These are planned for Week 13 / Dec 8–9, ahead of the Dec 10 presentation. The web demo can walk through them in class, but they are not in the Xcode app yet:

- Pairing (type the code the Mac shows)
- Live networking / the relay (so the phone shows real tracks away from the Mac; the relay should never send chat text)
- Buzz on "Your turn" through the free ntfy app
- Live receipts (the receipt screen now uses the same made-up sample data)

## Run the SwiftUI mockup

Open `Derby.xcodeproj` in Xcode, pick an iPhone simulator, and press Run. To install on a phone, pick a free Apple account under Signing & Capabilities (reinstall every 7 days). Details are in the [phone README](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/phone/README.md).

This write-up was assembled in a Linux environment without Xcode, so the Swift app has not been compiled or run here.

Written with AI assistance (Grok Bot, an AI assistant working in my GitHub account), from my request to switch the MoLab final to Derby, catch up the missed weekly assignments, and make an interactive presentation demo for class.
