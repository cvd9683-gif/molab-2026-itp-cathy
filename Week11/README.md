# Week 11 — Final project update: Derby for iPhone

Homework: [Week 11 Final Project Proposal - Workshop 1](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/11_proposal.md#homework-week11) — continue the final project, say how you'll track it, and put a link on the wiki.

This week is a catch-up, written on Thursday, Dec 3, 2026, after Week 11's due date (Thursday, Nov 12). I'm changing the final project. Weeks 09 and 10 stay as they were submitted — the **Date Dice** proposal — but the app I'm building now is **Derby for iPhone**. I'm making Derby for two classes: Derby for Mac in Web Tools for Creative Work (presented Tuesday, Dec 8) and Derby for iPhone in this class (presented Thursday, Dec 10). That way it stays one product. The iPhone app is a view-only companion to the Mac app, with the same horses, silk colors, and fonts.

## How I track the project

All of the iPhone code lives in one place, the Derby repo, on the branch `claude/vibrant-pasteur-hbap0m`:

https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone

The agreed must / should / not-now list is [`SCOPE.md`](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/SCOPE.md) in that same repo. The default `main` branch does not contain `ai-companion/` yet, so every link has to target that branch.

This MoLab repo keeps a thin week folder (this page, plus [wiki notes](./wiki.md)) and links to that codebase, instead of copying the Xcode project each week. That way the two classes don't end up with two copies that drift apart.

## Phone vs Mac

**Derby for Mac** is the control surface. It's a draggable horse button and a dropdown of lanes, talking to a local hub on the Mac. It tracks Claude Code (with Allow / Deny for permissions), browser chats, and the Claude app, and it can end a chat and print a receipt.

**Derby for iPhone** is a portrait, view-only companion. It shows the same tracks — same horses and silk colors, "Your turn" highlighted, and an icon for where each chat lives (Terminal, Mac app, or browser). You pair it by typing a code the Mac shows. A small relay keeps the tracks in sync without sending chat text. When a chat becomes "Your turn," the phone can buzz through the free ntfy app. The phone does not end chats or answer Allow / Deny.

## Agreed scope for the iPhone app (from SCOPE.md, Dec 3)

**Must:**

- A SwiftUI app on my iPhone, installed with my free Apple account through Xcode (reinstall every 7 days)
- Pairing: type the code the Mac shows
- Your tracks, view-only, with the same horses and silk colors
- Works away from the Mac through a small free relay. The Mac sends only chat name, service, state, and where it lives — never chat text
- Buzz on "Your turn" through the free ntfy app

**Should** (after the musts):

- Receipts on the phone (read-only)
- A setting to hide chat names, so the relay only knows "Claude chat 1"

**Not in this version:**

- Live Activities and the iPhone Dynamic Island (that needs Apple's paid push)
- Actions from the phone (End, Allow / Deny)
- App Store or TestFlight

## Plan from here

- Week 12: first SwiftUI mockup (three screens, made-up data), plus an interactive presentation demo of the flow. See [`Week12`](../Week12).
- Week 13: pairing, the relay, and the ntfy buzz in the Swift app (planned for Dec 8–9, after the Mac final), plus docs and presentation prep for Dec 10.

Written with AI assistance (Grok Bot, an AI assistant working in my GitHub account), from my request to switch the MoLab final from Date Dice to Derby and to catch up the missed weekly assignments.
