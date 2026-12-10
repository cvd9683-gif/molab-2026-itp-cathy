# Week 13 — Derby for iPhone: live data, pairing, the buzz, and the design process

Homework: [Week 13 Final Project Workshop 3](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/13_workshop.md#homework-week13): keep working on the final, get the presentation ready, finish the documentation (sources, lessons learned, next steps), and make the app buildable and testable by another person.

In Week 12 the app was a mockup with made-up data. This week it became a real app. It pairs with my Mac once, shows my actual AI chats live as horses on a track, and my phone buzzes when a chat is waiting on me. I also tried three layouts for the phone and wrote the final presentation.

## Where the code lives

As in Weeks 11 and 12, the code is not copied here. It lives in the Derby repo:

| What | Branch | Link |
| --- | --- | --- |
| iPhone app (SwiftUI) | `claude/vibrant-pasteur-hbap0m` | [ai-companion/phone](https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/phone) |
| Relay (Node) | `claude/vibrant-pasteur-hbap0m` | [ai-companion/relay](https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/relay) |
| Mac side of the relay | `claude/vibrant-pasteur-hbap0m` | [hub/relay.mjs](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/hub/relay.mjs) |
| Final deck + script | `claude/focused-ptolemy-a4ognq` | [derby/phone.html](https://github.com/cvd9683-gif/creative-tools/blob/claude/focused-ptolemy-a4ognq/derby/phone.html), [derby/phone-script.md](https://github.com/cvd9683-gif/creative-tools/blob/claude/focused-ptolemy-a4ognq/derby/phone-script.md) |

The default `main` branch has neither the phone app nor the deck yet.

## What I built, in order

| When | Commit | What changed |
| --- | --- | --- |
| Thu Dec 3 | [ce30d72](https://github.com/cvd9683-gif/creative-tools/commit/ce30d72) | First mockup, made-up data (Week 12) |
| Thu Dec 3 | [67dede3](https://github.com/cvd9683-gif/creative-tools/commit/67dede3) | The relay, the Mac's link to it, and the ntfy buzz on "your turn" (`npm run phone`) |
| Thu Dec 3 | [5be4646](https://github.com/cvd9683-gif/creative-tools/commit/5be4646) | The phone shows real data: pairing screen, live board, riders |
| Fri Dec 4 | [8e4819e](https://github.com/cvd9683-gif/creative-tools/commit/8e4819e) | The relay is ready to go online: signed keys that survive a restart, and a Render setup |
| Fri Dec 4 | [4fa4ece](https://github.com/cvd9683-gif/creative-tools/commit/4fa4ece) | The finish post matches the design spec |
| Wed Dec 9 – Thu Dec 10 | [84028e0](https://github.com/cvd9683-gif/creative-tools/commit/84028e0), [03e88e1](https://github.com/cvd9683-gif/creative-tools/commit/03e88e1) | Layout tests, the "how it works" study guide, and the final deck and script (the "Derby mobile app" chat) |

![Pairing screen](./screenshots/pair.png)

![Live tracks: one working, one your turn, one working](./screenshots/live-tracks.png)

## How it works

Your phone never talks to your AI chats. It watches a copy of the race that your Mac posts online. There are four stops:

1. **Your chat.** Each AI tool tells Derby on the Mac whether it's working or waiting. Claude Code calls Derby itself through hooks. Browser chats are read by the Chrome extension. The Claude and Grok apps are read through macOS Accessibility.
2. **Derby on the Mac.** The hub keeps the full picture. For the phone it makes a small **board**, one entry per chat, with only five fields: name, service, state, where it lives, and when the reply started. That one function, `boardOf()`, is the privacy line. No chat text leaves the Mac.
3. **The relay.** A small Node server on Render's free plan. It keeps only the latest board, in memory. The phone uses a **long poll**: it asks "anything new?" and the relay holds the question open for up to 25 seconds, so the board feels live without Apple's paid push service.
4. **The iPhone.** SwiftUI, view-only. `Relay.swift` runs the long poll while the app is open and redraws the horses. A horse at the gate is idle. A galloping horse is working. A horse at the lit finish post is your turn. Its spot shows time since the reply started, never "progress," because the AI can't say how close it is to done.

**Pairing happens once.** The Mac shows a 6-letter code (`npm run phone -- code`). The phone sends it to the relay and gets a key, which it keeps in the iOS Keychain. A code works once, for 10 minutes. The app goes back to the pairing screen only if you unpair it, or if you delete it.

**The buzz.** When a chat turns "your turn," the Mac sends one line to the free **ntfy** app, such as "Trip planning: your turn." That's how the phone buzzes even when Derby is closed.

**The phone is a window, not a remote.** Allow, Deny, and End stay on the Mac, on purpose.

## The design process: three layouts

The Week 12 mockup copied the Mac: one lane per chat, in a list. It was clear, but on the phone it didn't feel like anything was moving. In the "Derby mobile app" chat I put three layouts side by side as live phone mockups, with the same made-up chats:

- **A. The ground moves.** The same lanes, but the turf scrolls under a galloping horse.
- **B. Home stretch.** One track seen from behind, with horses running away from you toward the finish post at the top.
- **C. One big horse per page.** You swipe through chats one at a time.

I had also tried an oval track. It looked busy and didn't feel natural.

The choice: **B on top, C underneath.** The home stretch shows the whole race. Under it is one card per chat that you swipe through, and you swipe up for details. When a horse finishes, its number gets a yellow ring, so you know what to tap.

**Status:** this layout is designed (the mockup page and the deck's drawn iPhone), but it is **not in the Swift code yet**. The app on GitHub still shows the lane list in the screenshot above. See [Next steps](#next-steps).

## How another person can build and test it

You need a Mac with Xcode (iOS 17+ target). No Apple developer account is needed for the Simulator.

1. Get the code and open the project:

   ```bash
   git clone -b claude/vibrant-pasteur-hbap0m --single-branch https://github.com/cvd9683-gif/creative-tools.git
   ```

   ```bash
   open creative-tools/ai-companion/phone/Derby.xcodeproj
   ```

2. **Without Derby for Mac (easiest):** in Xcode, open Product › Scheme › Edit Scheme… › Run › Arguments, add `-demo 1` under "Arguments Passed On Launch", then press **Cmd + R**. The app opens on a made-up session (under a "Made-up data" strip). You can tap any track and the receipt.
3. **With Derby for Mac, on the same Wi-Fi:** on the Mac, in `creative-tools/ai-companion`, run `npm run relay`, then `npm run phone -- connect http://127.0.0.1:8787`, then `npm run phone -- code`. In the phone app, enter `http://<the Mac's Wi-Fi IP>:8787` and the code. Plain `http` works only in the Debug build.
4. **On a real iPhone:** pick your free Apple account under Signing & Capabilities. A free account signs the app for 7 days. After that, plug in and press Run again. The Keychain keeps you paired.

More detail: the [phone README](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/phone/README.md) and the [relay README](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/relay/README.md).

## Lessons learned

- **Design first, then build.** Looking at three layouts side by side, on phone-sized frames, settled in minutes what weeks of the lane list didn't. It's the same lesson as the Figma-first plan from Week 10.
- **A free Apple account shapes the app.** Live Activities, the Dynamic Island, and real push notifications need Apple's push service and the $99 account. A long poll while the app is open, plus ntfy for the buzz, gets close without it.
- **Free servers fall asleep.** Render's free plan sleeps after about 15 minutes with no visitors and takes up to a minute to wake. At first pairing seemed to fail. The app now waits up to a minute and says so, and keys are signed so a restart doesn't unpair the phone.
- **Privacy is easier as one small function.** Deciding exactly five fields in `boardOf()`, and testing it, made "no chat text leaves my Mac" something I can prove, not just say.
- **Don't fake progress.** An AI can't say how close it is to done, so the horse moves by time and only reaches the finish on "your turn."
- **One project, two classes.** Keeping one codebase and thin week folders here stopped two copies from drifting apart. The cost is that the work is spread across branches; see below.

## Next steps

1. **Build the home-stretch layout in SwiftUI.** The track on top, swipe cards below, swipe up for details, and a yellow ring on the finished horse's number.
2. **Merge into one branch.** Bring the deck branch and the app branch together, then into `main`, so all links point to one place.
3. **Dynamic Island and Lock Screen** (Live Activities), once there's a paid developer account.
4. **Live receipts on the phone**, showing where your tokens went. The receipt screen still uses made-up data.
5. **TestFlight**, so friends can install it without Xcode.

## Sources and references

- Course: [content-2026-itp](https://github.com/molab-itp/content-2026-itp), Weeks 11–14
- Apple: SwiftUI `NavigationStack` and `navigationDestination`, `URLSession` async `data(for:)`, Keychain Services (`SecItemAdd` / `SecItemCopyMatching`), Info.plist `NSAppTransportSecurity` › `NSAllowsLocalNetworking`
- [ntfy](https://ntfy.sh): a free push notification app and service, used for the buzz
- [Render](https://render.com) free web service: hosts the relay
- Fonts (SIL Open Font License): Atkinson Hyperlegible Next and Mono (Braille Institute), Big Shoulders, Shantell Sans
- Horse drawing and rider sprites: my own, from Derby for Mac's design system (`ai-companion/design/`)
- Derby for Mac (Web Tools for Creative Work, presented Dec 8): the hub, the sensors, and the design system the phone shares

Written with AI assistance (Claude Code). The app code, relay, layout mockups, study guide, and deck came from my Derby chats in Claude Code; see [`wiki.md`](./wiki.md) and [`AI-PROMPTS.md`](../AI-PROMPTS.md). This write-up was assembled in a Linux environment without Xcode, so the Swift app was not built or run here.
