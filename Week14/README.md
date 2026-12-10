# Week 14 — Final presentation: Derby for iPhone

[Week 14 Final Project Presentations](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/14_presentation.md). Presented Thursday, Dec 10, 2026.

Derby for iPhone tells you which of your AI chats is waiting on you, even when you're away from your laptop. Every chat on your Mac is a horse. It runs while the AI works, and when it reaches the finish the phone buzzes. The full write-up (how it works, process, lessons, next steps, sources) is in [Week 13](../Week13/README.md).

## The deck

- Slides: [`derby/phone.html`](https://github.com/cvd9683-gif/creative-tools/blob/claude/focused-ptolemy-a4ognq/derby/phone.html) (branch `claude/focused-ptolemy-a4ognq`). Open it in a browser from a clone of that branch. Keys: → next, ← back, **F** full screen, **N** shows the script under the slides.
- Script: [`derby/phone-script.md`](https://github.com/cvd9683-gif/creative-tools/blob/claude/focused-ptolemy-a4ognq/derby/phone-script.md)

```bash
git clone -b claude/focused-ptolemy-a4ognq --single-branch https://github.com/cvd9683-gif/creative-tools.git derby-deck
```

```bash
open derby-deck/derby/phone.html
```

Ten slides: what it is · how it started (Derby for Mac) · why a phone · how it works (four stops) · the code, part by part · what I changed for the phone (list → oval → home stretch) · what's next · live demo · thank you.

## Live demo checklist

Before class:

1. Derby for Mac is running.
2. Open the relay's address (`derby-relay.onrender.com`) once in a browser to wake the free server (up to a minute).
3. The phone shows "Linked to your Mac." If it's been more than 7 days since the last install, plug in and press Run in Xcode first.
4. ntfy is installed on the phone and subscribed. Send yourself one test buzz.
5. Mirror the phone: QuickTime › File › New Movie Recording › pick the iPhone as the camera.

During the demo: send Claude Code a short message on the Mac. A horse leaves the gate. When it finishes, its number gets the yellow ring and the phone buzzes. Swipe to its card, then swipe up (or tap) for that chat's details.

The home-stretch layout is commit [77c352e](https://github.com/cvd9683-gif/creative-tools/commit/77c352e) on branch `claude/derby-phone-mac`. Make sure the phone has that build: Run from Xcode on the Mac. If the phone still shows the older list, tap the yellow-bordered card instead of swiping up.

If it doesn't connect: "The free server is asleep, it takes a minute." Then switch to the Simulator with `-demo 1`.
