# Wiki 13 — Cathy

## Links

**This week's write-up:** [`README.md`](./README.md): how it works, the three layouts, how to build and test it, lessons learned, next steps, and sources.

**Code:** [creative-tools / ai-companion/phone](https://github.com/cvd9683-gif/creative-tools/tree/claude/derby-phone-mac/ai-companion/phone) on branch `claude/derby-phone-mac` (the final version, commit [77c352e](https://github.com/cvd9683-gif/creative-tools/commit/77c352e)). **Deck and script:** [derby/phone.html](https://github.com/cvd9683-gif/creative-tools/blob/claude/focused-ptolemy-a4ognq/derby/phone.html) and [derby/phone-script.md](https://github.com/cvd9683-gif/creative-tools/blob/claude/focused-ptolemy-a4ognq/derby/phone-script.md) on branch `claude/focused-ptolemy-a4ognq`.

Homework: [Week 13](https://github.com/molab-itp/content-2026-itp/blob/main/weeks/13_workshop.md#homework-week13).

## Progress

- The app went from made-up data to live data. It pairs with my Mac once with a 6-letter code and keeps its key in the Keychain. Then it shows my real chats as horses, through a small relay that never sees chat text.
- The phone buzzes on "your turn" through the free ntfy app.
- The relay is ready to run online (Render), with signed keys so a restart doesn't unpair the phone.
- I installed it on my iPhone, fixed three pairing bugs I hit myself, and paired my phone to my real chats.
- I built an oval racetrack, decided it didn't feel like traveling, compared three layouts at phone size, and chose my own mix: the home stretch on top, swipe cards underneath, swipe up for details, and a yellow ring on the finished horse. It's built in SwiftUI. The full process with my own words is in the [README](./README.md#my-process-wed-dec-9-the-night-before-the-presentation).
- I made a "how it works" study guide and the final deck with a spoken script.
- The app can be tested by another person without my Mac: run it with `-demo 1` (steps in the README).

## Problems

- Render's free relay sleeps after about 15 minutes, so pairing seemed to fail at first. It's fixed in the app, but I have to wake the relay before a demo.
- My Mac's copy of the code and GitHub's had split. The final app is on its own branch for now (`claude/derby-phone-mac`); only `ai-companion/.gitignore` conflicts when merging. I haven't tried the new layout's swipes and haptics on my phone yet.
- The ntfy buzz was built but not yet tried on my phone (as of the Derby STATUS file).
- The work is spread across two branches in the Derby repo, and `main` has neither.
- A free Apple account means reinstalling every 7 days, and no Dynamic Island or real push.

## Plans

- Merge the branches; try the new layout on my phone.
- Real receipts and "hide names" on the phone.
- Merge the deck branch and the app branch, then merge into `main`.
- After the class: Live Activities, live receipts on the phone, and TestFlight.

## Questions

- Is the `-demo 1` mode enough for "testable by another person," or should the relay stay online for testers?

## AI prompts

**1. Wed Dec 9 – Thu Dec 10, 2026.** Tool: **Claude Code** ("Derby mobile app" chat, working in the Derby repo).

- My prompts are quoted in order, with times, in the README's [My process](./README.md#my-process-wed-dec-9-the-night-before-the-presentation) section. That chat wrote the record of them for this write-up.
- **Produced:** end-to-end testing on my phone and pairing fixes; an oval racetrack (dropped); the mix layout in SwiftUI, `HomeView.swift` (commit [77c352e](https://github.com/cvd9683-gif/creative-tools/commit/77c352e)); a side-by-side page of three phone layouts; a "How Derby for iPhone works" study guide with code excerpts and lines to say aloud; the final deck and script ([84028e0](https://github.com/cvd9683-gif/creative-tools/commit/84028e0)); and a fix so the slide text stays dark in dark mode ([03e88e1](https://github.com/cvd9683-gif/creative-tools/commit/03e88e1)).

**2. Thursday, Dec 10, 2026.** Tool: **Claude Code** (this repo).

- **Prompt:**
> Include the Derby app in like the process and how we did that from this chat called Derby mobile app. Are you able to see what's in that and then properly upload it to the GitHub for mobile app development? But then can you also tell me if there's any other tweaks that I'm missing?
- **Produced:** This Week 13 folder, the Week 14 presentation folder, and updates to the root README and `AI-PROMPTS.md`.

**3. Thursday, Dec 10, 2026.** Tool: **Claude Code** (this repo).

- **Prompt:**
> To ask the Derby live chat for information you might need for documentation. This is when you have our searching for code. It's like listed processes. This is for the final project, so it should be clearly listed out what my thought process was.
- **Produced:** I passed a request to the "Derby mobile app" chat and brought its record back. The README's process section is built from it.
