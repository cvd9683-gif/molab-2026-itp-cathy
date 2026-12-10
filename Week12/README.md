# Week 12 — Derby for iPhone, first mockup

Homework: [Week 12 Final Project Workshop 2](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/12_workshop.md#homework-week12) — keep working on the final, say how you'll track it, and put a link on the wiki.

This week is also a catch-up, written on Thursday, Dec 3, 2026, after Week 12's due date (Thursday, Nov 19). I built the first SwiftUI mockup of Derby for iPhone: three screens (Tracks, one track, and a receipt) with made-up sample data, matching the Mac app's horses, silk colors, and fonts. That mockup was committed the same day. For the class demo, I'll open the Xcode project and tap through those screens live.

## Where the Xcode project lives

The project is not copied into this folder. It lives in the Derby repo, on the branch `claude/vibrant-pasteur-hbap0m` (the default `main` branch does not contain `ai-companion/` yet):

- Folder: https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone
- Xcode project: https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone/Derby.xcodeproj

The first mockup commit is [ce30d72](https://github.com/cvd9683-gif/creative-tools/commit/ce30d72) (Thursday, Dec 3, 2026, 1:42 PM ET): "Derby for iPhone: first mockup (SwiftUI, made-up data, view-only)." Run steps also live in the [phone README](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/phone/README.md).

## How to open and run the live demo in Xcode

1. Clone the branch (or `git pull` if you already have it), then open the project:

   ```bash
   git clone -b claude/vibrant-pasteur-hbap0m --single-branch https://github.com/cvd9683-gif/creative-tools.git
   open creative-tools/ai-companion/phone/Derby.xcodeproj
   ```

   If the repo is already cloned:

   ```bash
   cd creative-tools
   git fetch origin
   git checkout claude/vibrant-pasteur-hbap0m
   git pull
   open ai-companion/phone/Derby.xcodeproj
   ```

2. In Xcode, select an iPhone Simulator (iOS 17+) or a plugged-in iPhone. To run on a device, pick a free Apple account under Signing & Capabilities (the phone README notes you have to reinstall every 7 days).

3. Press **Cmd + R** (Run). When the app launches, tap through **Tracks → Track Detail → Receipt**.

The app is view-only, with made-up sample data. A "Made-up data" strip is on every screen.

To jump straight to a screen (handy for screenshots), the phone README also documents:

```bash
xcrun simctl launch booted edu.nyu.itp.derby -screen receipt
```

(`-screen track1` … `track4` also work.)

This write-up was assembled in a Linux environment without Xcode, so the Swift app has not been compiled or run here.

## What's built right now

A native SwiftUI iPhone app (`Derby.xcodeproj`), iOS 17+, bundle ID `edu.nyu.itp.derby`, version 0.1. View-only, with hardcoded sample data from `SampleData.swift` (the made-up "gig poster" session from the Derby PRD). The UI can say "Linked to your Mac," but it is not actually paired.

Three screens:

1. **Tracks** — one lane per chat. The horse's spot shows the state: gate = idle, mid-track = working (it gallops), finish with the lit yellow bulb = your turn. An icon shows where the chat lives (Terminal, Mac app, or browser).
2. **One track** — state, where it lives, and Claude's checklist.
3. **Receipt** — read-only: one bar, one sentence, one prompt to try.

The horse drawing is copied from the Mac app so both match. The fonts are copies of the Derby design system (Atkinson Hyperlegible, Big Shoulders, Shantell Sans).

Screenshots from that mockup:

![Tracks](./screenshots/01-tracks.png)

![One track open](./screenshots/02-track-open.png)

![Receipt](./screenshots/03-receipt.png)

## What's not built yet

These were planned for Week 13. Pairing, the relay, and the ntfy buzz were built on Dec 3–4; see [Week 13](../Week13/README.md). The list below is how it stood in Week 12:

- Pairing (type the code the Mac shows)
- Live networking / the relay (so the phone shows real tracks away from the Mac; the relay should never send chat text)
- Buzz on "Your turn" through the free ntfy app
- Live receipts (the receipt screen now uses the same made-up sample data)

Written with AI assistance (Grok Bot, an AI assistant working in my GitHub account), from my request to switch the MoLab final to Derby, catch up the missed weekly assignments, and run the Xcode app as the class demo.
