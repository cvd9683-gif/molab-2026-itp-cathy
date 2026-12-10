# Week 13 — Derby for iPhone: live data, pairing, the buzz, and the design process

Homework: [Week 13 Final Project Workshop 3](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/13_workshop.md#homework-week13): keep working on the final, get the presentation ready, finish the documentation (sources, lessons learned, next steps), and make the app buildable and testable by another person.

In Week 12 the app was a mockup with made-up data. This week it became a real app. It pairs with my Mac once, shows my actual AI chats live as horses on a track, and my phone buzzes when a chat is waiting on me. I also tried an oval racetrack and three other layouts, built the one I chose, and wrote the final presentation.

## Where the code lives

**The final iPhone app is copied into this repo: [`Week13/DerbyPhone`](./DerbyPhone)** (open `DerbyPhone/Derby.xcodeproj`). It's the version on my phone.

The rest of Derby (the Mac app, the relay, the deck) lives in the Derby repo:

| What | Branch | Link |
| --- | --- | --- |
| iPhone app (SwiftUI), final version | `claude/derby-phone-mac` | [ai-companion/phone](https://github.com/cvd9683-gif/creative-tools/tree/claude/derby-phone-mac/ai-companion/phone) |
| Relay (Node) | `claude/vibrant-pasteur-hbap0m` | [ai-companion/relay](https://github.com/cvd9683-gif/creative-tools/tree/claude/vibrant-pasteur-hbap0m/ai-companion/relay) |
| Mac side of the relay | `claude/vibrant-pasteur-hbap0m` | [hub/relay.mjs](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/hub/relay.mjs) |
| Final deck + script | `claude/focused-ptolemy-a4ognq` | [derby/phone.html](https://github.com/cvd9683-gif/creative-tools/blob/claude/focused-ptolemy-a4ognq/derby/phone.html), [derby/phone-script.md](https://github.com/cvd9683-gif/creative-tools/blob/claude/focused-ptolemy-a4ognq/derby/phone-script.md) |

The Derby repo's `main` branch has neither the phone app nor the deck yet, so this repo keeps its own copy of the app.

## What I built, in order

| When | Commit | What changed |
| --- | --- | --- |
| Thu Dec 3 | [ce30d72](https://github.com/cvd9683-gif/creative-tools/commit/ce30d72) | First mockup, made-up data (Week 12) |
| Thu Dec 3 | [67dede3](https://github.com/cvd9683-gif/creative-tools/commit/67dede3) | The relay, the Mac's link to it, and the ntfy buzz on "your turn" (`npm run phone`) |
| Thu Dec 3 | [5be4646](https://github.com/cvd9683-gif/creative-tools/commit/5be4646) | The phone shows real data: pairing screen, live board, riders |
| Fri Dec 4 | [8e4819e](https://github.com/cvd9683-gif/creative-tools/commit/8e4819e) | The relay is ready to go online: signed keys that survive a restart, and a Render setup |
| Fri Dec 4 | [4fa4ece](https://github.com/cvd9683-gif/creative-tools/commit/4fa4ece) | The finish post matches the design spec |
| Wed Dec 9 | [08b605f](https://github.com/cvd9683-gif/creative-tools/commit/08b605f) | Picked the app back up; tested end to end on my phone; fixed pairing; tried and dropped an oval racetrack |
| Wed Dec 9 | [77c352e](https://github.com/cvd9683-gif/creative-tools/commit/77c352e) | The chosen layout in SwiftUI (`HomeView.swift`): home stretch on top, swipe cards, swipe up for details, yellow ring, haptics; plus an app icon |
| Wed Dec 9 | [84028e0](https://github.com/cvd9683-gif/creative-tools/commit/84028e0), [03e88e1](https://github.com/cvd9683-gif/creative-tools/commit/03e88e1) | Final deck and script; slide text locked to daytime colors |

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

## My process (Wed Dec 9, the night before the presentation)

**With pictures of every step, and the Derby for Mac decisions it grew out of: [`PROCESS.md`](./PROCESS.md).**

All of this happened in one Claude Code chat, "Derby mobile app." Times are New York time. My messages are quoted exactly, typos included.

### Part 1: Getting it onto my phone

1. **9:08 AM.** *"alright lets continue work on the mobile app for derby"*
   I wanted to pick the iPhone app back up before the final. Claude found the app, merged the latest code ([08b605f](https://github.com/cvd9683-gif/creative-tools/commit/08b605f)), and checked it against `SCOPE.md`. Pairing, the view-only tracks, and the relay were built. The buzz was built but had never been tried on a phone. Real receipts and hiding names on the phone weren't done.

2. **2:57 PM.** *"why cant u just make it a swift file didnt u do it last time"*
   The chat ran in the cloud on Linux, so it could write Swift but not build or run it. There were two options: Claude writes and I run it in Xcode, or I connect my Mac.

3. **3:38 PM.** *"i want to do 2 how do i do it"*
   **Decision:** connect my Mac through Remote Control, so Claude could build in Xcode and check the Simulator itself, instead of me relaying errors back and forth.

4. **3:41 PM.** *"1 tbh go in order"*
   **Decision:** test end to end first, then do the rest in order. Claude opened Derby for Mac, built the app, and paired the Simulator through the online relay. My real chats appeared. It fixed one bug (cloud sessions showed as browser tabs) and turned on the ntfy buzz.

5. **8:12 PM.** *"how do i open that file"*, then a screenshot of an Xcode error ("developer certificate not trusted").
   The app installed on my phone. Then I trusted my developer account in the phone's Settings.

6. **8:16 PM.** *"what command do i use for thenpm run relay on my laptop"*
   The old pairing screen told me to run `npm run relay`. I didn't need to, because the relay was already online. That told me the screen's instructions were out of date.

7. **8:17 PM.** A screenshot of the pairing screen saying "That address doesn't look right."
   The address box was empty. The grey "192.168…" was only placeholder text, so it looked filled in. **Fix:** the box now fills in the online relay address, and the hints no longer mention `npm run relay`.

8. **8:20 PM.** *"Says can't reach Derby relay on reader.com. Is the relay running in this iPhone on the same Wi-Fi? And it is. So."*
   The free relay was asleep, the app gave up after 10 seconds, and the message wrongly blamed Wi-Fi. **Fix:** the app waits up to 60 seconds and gives a clearer error.

9. **8:32 PM.** *"The code didn't work."*
   Pairing codes live only in the relay's memory, so a code is lost when the relay sleeps or restarts. **Fix:** make a fresh code right after the relay wakes up.

10. **8:36 PM.** *"Yes, it did."* The fresh code paired my phone. My real chats were on my iPhone.

### Part 2: Making it feel alive

11. **8:35 PM.** *"For the sake of the class, should we add more interactivity in the app itself? Also, maybe we make the interface different. We make it look like a racetrack, so it's more alive, and then you can click on each horse around the racetrack. Or we can make it like an assistive touch, like dot thing that also shows up when you're like scrolling on your feed and stuff like that, because that's like mainly like solves the problem of when I'm waiting for my agent to finish, then I just go scroll and I forget that it's doing something."*
    This is the core of the project: **"when I'm waiting for my agent to finish, then I just go scroll and I forget."** I had two ideas:
    - **An AssistiveTouch-style dot** over my feed. iOS doesn't let apps draw over other apps. The closest thing, a Live Activity, needs Apple's paid push service. For now, the ntfy buzz is what reaches me while I scroll.
    - **A racetrack** so it's "more alive," where you tap each horse. *"And you can go ahead and build."* Claude built an oval (`RacetrackView.swift`), with horses you tap, haptics, and a Track/List switch.

12. **8:57 PM.** *"The whole track is actually kind of ugly. It just like doesn't look as natural. Doesn't feel like we're traveling as much. So I'm interested in what other layout ideas we can have for mobile, and then we pick one and we just do that."*
    **Decision:** drop the oval. It went in circles, and I wanted the feeling of *traveling* toward a finish. The app went back to the list. In the same message I asked to be taught how the code works so I could explain it to the class, and whether pairing happens every time. (It happens once: the key stays in the iPhone's Keychain.) That became the study guide, "How Derby for iPhone works." Claude suggested four layouts: ground moves, home stretch, one big horse, and a Home Screen widget.

13. **9:06 PM.** *"Let me pick the layout first, then you can do the slides."*
    **9:07 PM.** *"i want to quickly preview them on a mock up on the laptop in mobile size pls"*
    I wanted to *see* the options at real phone size before choosing, not pick from descriptions. Claude made a page with layouts 1, 2, and 3 side by side in phone frames.

14. **9:11 PM.** *"Or like I like a combination of 2 and 3, maybe 2 is like the overall view and 3 is how the list looks, and like I like the fact that you can slide through them like cards and maybe if you swipe up it's like the actual chat information."*
    **Decision:** my own mix. Layout 2 (the home stretch) is the overview, layout 3 (one big horse) becomes cards you swipe through, and swiping up shows that chat's details.

15. **9:15 PM.** *"Okay, I like the mixed layout. One thing is, like, when the horses are done, I think there should be a yellow ring around their numbers so that we know what to click on as users."*
    The yellow ring is there **"so that we know what to click on as users"**: the finished horse tells you where to tap. **9:17 PM.** *"So actually do the slides after you do the other parts of the app that need to be built."* Claude built the mix in SwiftUI (`HomeView.swift`): the race on top, swipe cards, swipe up or tap for details, a yellow ring on a your-turn horse's number, haptics, and an app icon. It built and was checked in a Simulator screenshot. It's saved as commit [77c352e](https://github.com/cvd9683-gif/creative-tools/commit/77c352e).

### Part 3: Explaining it

16. **9:15 PM**, same message: *"the slides should be answering what it is, and then how it started. So, like, as a Mac app, why I decided to make it an app, and then explaining like the different parts of the code, kind of like the study sheet, but like really high level. So most of it can be in my script, and then give me a script, and then I'll have the study guide next to me for questions."*
    Few words on the slides, the explanation in my script, and the study guide beside me for questions. The deck and script are [84028e0](https://github.com/cvd9683-gif/creative-tools/commit/84028e0).

17. **10:35 PM.** *"The one thing about the slides is the white text. You can't really read it because of the sky, so maybe make it black."*
    My laptop is in dark mode, so the deck switched to night colors. **Fix:** the deck is locked to daytime colors ([03e88e1](https://github.com/cvd9683-gif/creative-tools/commit/03e88e1)).

### Options I turned down

| Option | What happened | What I said |
| --- | --- | --- |
| The list (lanes) | Built in Week 12. Kept as the backup (`-layout list`) | I wanted it "more alive" |
| AssistiveTouch-style dot | Not possible: iOS doesn't let apps draw over other apps | My idea; it led to keeping the ntfy buzz |
| Oval racetrack | Built, then reverted | "kind of ugly… doesn't look as natural. Doesn't feel like we're traveling as much" |
| 1 · Ground moves | Mockup only | Chose 2 + 3 instead |
| 2 · Home stretch | **Kept** as the overview | "2 is like the overall view" |
| 3 · One big horse | **Kept** as the swipe cards | "I like the fact that you can slide through them like cards" |
| Home Screen widget | Idea only | No comment |

### Bugs and fixes

| Problem | Cause | Fix |
| --- | --- | --- |
| Cloud chats looked like browser tabs (globe icon, "Claude") | Wrong place label | Cloud icon and "Claude Code" |
| "That address doesn't look right" | The address box was empty; the grey text was a placeholder | The box fills in the online relay address |
| "Can't reach Derby relay…" blamed Wi-Fi | The free relay was asleep; the app gave up after 10 seconds | Waits up to 60 seconds, with a clearer error |
| "The code didn't work" | Codes live only in the relay's memory and are lost on restart | Make a fresh code right after waking the relay |
| Oval: horses bunched up and faced backwards | Track math | Fixed, then the oval was dropped |
| Deck: white text on the sky | Dark mode switched the deck to night colors | Locked to daytime colors |

### What I tested myself

- Installed the app on my iPhone through Xcode, and trusted my developer account. ✅
- Pairing: hit the empty-address error, opened the relay in my browser (it answered), hit "can't reach" and a dead code, then paired successfully. ✅
- Looked at the oval and rejected it.
- Compared the layout mockups on my laptop and chose the mix.
- Installed the mix layout on my phone. It shows up there. ✅
- Not tested yet: the ntfy buzz on my phone.

## How another person can build and test it

You need a Mac with Xcode (iOS 17+ target). No Apple developer account is needed for the Simulator.

1. Get the code and open the project:

   ```bash
   git clone https://github.com/cvd9683-gif/molab-2026-itp-cathy.git
   ```

   ```bash
   open molab-2026-itp-cathy/Week13/DerbyPhone/Derby.xcodeproj
   ```

2. **Without Derby for Mac (easiest):** in Xcode, open Product › Scheme › Edit Scheme… › Run › Arguments, add `-demo 1` under "Arguments Passed On Launch", then press **Cmd + R**. The app opens on a made-up session (under a "Made-up data" strip). You can tap any track and the receipt.
3. **With Derby for Mac, on the same Wi-Fi:** on the Mac, in `creative-tools/ai-companion`, run `npm run relay`, then `npm run phone -- connect http://127.0.0.1:8787`, then `npm run phone -- code`. In the phone app, enter `http://<the Mac's Wi-Fi IP>:8787` and the code. Plain `http` works only in the Debug build.
4. **On a real iPhone:** pick your free Apple account under Signing & Capabilities. A free account signs the app for 7 days. After that, plug in and press Run again. The Keychain keeps you paired.

More detail: the [phone README](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/phone/README.md) and the [relay README](https://github.com/cvd9683-gif/creative-tools/blob/claude/vibrant-pasteur-hbap0m/ai-companion/relay/README.md).

## Lessons learned

- **See it at real size before choosing.** The oval sounded good and looked wrong once built. Looking at three layouts side by side in phone-sized frames let me pick in minutes, and my choice was a mix nobody had proposed. It's the same lesson as the Figma-first plan from Week 10.
- **The feeling is the requirement.** "Doesn't feel like we're traveling" ruled out the oval. "So that we know what to click on" gave the yellow ring. Both came from how it felt to use, not from a feature list.
- **Test on the real phone early.** Each pairing bug (an empty address that looked filled in, a sleeping server blamed on Wi-Fi, a lost code) only showed up when I tried it myself.
- **The platform sets the edges.** iOS doesn't let apps draw over other apps, so my AssistiveTouch-dot idea wasn't possible. The buzz is the honest version of it.
- **A free Apple account shapes the app.** Live Activities, the Dynamic Island, and real push notifications need Apple's push service and the $99 account. A long poll while the app is open, plus ntfy for the buzz, gets close without it.
- **Free servers fall asleep.** Render's free plan sleeps after about 15 minutes with no visitors and takes up to a minute to wake. At first pairing seemed to fail. The app now waits up to a minute and says so, and keys are signed so a restart doesn't unpair the phone.
- **Privacy is easier as one small function.** Deciding exactly five fields in `boardOf()`, and testing it, made "no chat text leaves my Mac" something I can prove, not just say.
- **Don't fake progress.** An AI can't say how close it is to done, so the horse moves by time and only reaches the finish on "your turn."
- **One project, two classes.** Keeping one codebase and thin week folders here stopped two copies from drifting apart. The cost is that the work is spread across branches; see below.

## Next steps

1. **Test the ntfy buzz on my phone.** The mix layout is installed and shows up on my phone.
2. **Real receipts and "hide names" on the phone.** Both were next on the list after testing and are still open.
3. **Merge into one branch.** The final app is on `claude/derby-phone-mac`, because my Mac's copy and GitHub's had split (only `ai-companion/.gitignore` conflicts). Merge it with `claude/vibrant-pasteur-hbap0m` and the deck branch, then into `main`, so all links point to one place.
4. **Dynamic Island and Lock Screen** (Live Activities), once there's a paid developer account.
5. **TestFlight**, so friends can install it without Xcode.

## Sources and references

- Course: [content-2026-itp](https://github.com/molab-itp/content-2026-itp), Weeks 11–14
- Apple frameworks the app uses: SwiftUI, `URLSession`, Keychain Services. No Apple docs or course examples were opened during the Dec 9 chat. The iOS limits named here (no drawing over other apps, Live Activity updates need the paid push service, free installs last 7 days) came from Claude's own knowledge.
- Design ideas: the racetrack, the AssistiveTouch dot, the 2 + 3 mix, and the yellow ring were mine. Layouts 1–3 and the widget were Claude's suggestions.
- [ntfy](https://ntfy.sh): a free push notification app and service, used for the buzz
- [Render](https://render.com) free web service: hosts the relay
- Fonts (SIL Open Font License): Atkinson Hyperlegible Next and Mono (Braille Institute), Big Shoulders, Shantell Sans
- Horse drawing and rider sprites: my own, from Derby for Mac's design system (`ai-companion/design/`)
- Derby for Mac (Web Tools for Creative Work, presented Dec 8): the hub, the sensors, and the design system the phone shares

Written with AI assistance (Claude Code). The process above comes from the "Derby mobile app" chat's own record of it. See [`wiki.md`](./wiki.md) and [`AI-PROMPTS.md`](../AI-PROMPTS.md). The final app was built in Xcode on my Mac, run in the Simulator, and installed on my iPhone.
