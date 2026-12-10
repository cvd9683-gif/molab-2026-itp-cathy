# Derby for iPhone: my design process

How Derby for iPhone got from the Mac app to the version I presented on Thursday, Dec 10, 2026, step by step. It covers the decisions I made, the options I turned down and why, what broke and how it was fixed, and what I tested myself.

The Mac part comes from my Derby for Mac final (Web Tools for Creative Work, presented Tuesday, Dec 8) and its script. The phone part comes from the "Derby mobile app" chat in Claude Code (Wednesday, Dec 9). Quotes are my messages from that chat, typos included. Times are New York time.

- [Part 1 · Derby for Mac: where the phone app came from](#part-1--derby-for-mac-where-the-phone-app-came-from)
- [Part 2 · Derby for iPhone, step by step](#part-2--derby-for-iphone-step-by-step)
- [Options I turned down](#options-i-turned-down)
- [Bugs and fixes](#bugs-and-fixes)
- [What I tested myself](#what-i-tested-myself)
- [Sources and references](#sources-and-references)
- [What's next](#whats-next)

---

## Part 1 · Derby for Mac: where the phone app came from

**The problem.** I usually have Claude Code, Claude, Grok and ChatGPT open at once. Each chat takes a while, so I start another one, and then I'm clicking around checking which one is done. Or one finished ages ago and I didn't notice. My friend Akhil, who runs an AI startup, has the same problem across many terminals.

**The look.** My Pinterest moodboard was old racing posters, screen prints, a tarot card and patterns of little runners. I wanted Derby to feel flat and printed, fun to look at, not like another dashboard.

**First version (November): a race for your open chats.** Every chat gets a lane. The horse runs while the AI works, and when it crosses the finish line, it's your turn.

![The first version: one lane per chat](./process/01-mac-first-version.jpg)

**Decision: it had to be a Mac app, not a browser extension.** I used it every day while I built it. An extension only sees browser tabs, and half my chats are in Terminal and in apps.

**Decision: a pill, not the notch.** My first idea for the Mac was the notch, like the Dynamic Island on the iPhone: always there, and it grows when something happens. But on the Mac it had no room. One chat fit, not four. So I tried several shapes (A to E below) and landed on a small pill at the top of the screen: one horse, with every chat as a dot running around the edge. When it's your turn, the dot glows yellow. You can see everything at a glance, and it stays out of your way.

![Pill options A to E](./process/02-mac-pill-options.jpg)

**Decision: rules for the motion.** A horse moves by **time since the chat started, never "progress"**, because an AI can't say how close it is to done. **Yellow means only one thing: your turn.** And there's nothing that rewards you for using AI more: no points, no streaks.

**Testing with Akhil.** I gave it to Akhil and wasn't there to help, and that taught me the most:
- Installing was the worst part: his Mac said the app was damaged. I made a real installer.
- The Claude app didn't connect, because Derby checked too early. Now it waits.
- His browser chats didn't show (the extension isn't in the Chrome store yet), and he found the menu too big.
- Lesson: it has to work the way other people use AI, not just the way I do.

**What changed after testing.** The racing-poster look, where every AI gets its own jockey (Claude red with a star, ChatGPT blue with stripes). Derby now follows every chat in one place. And the receipt: when you end a chat, it shows where your tokens went, counted from Claude Code's own records.

![The racing-poster identity: icon, silks, inks and the race](./process/03-mac-racing-poster.jpg)

![Derby for Mac's menu](./process/04-mac-menu.jpg)

![The receipt](./process/05-mac-receipt.jpg)

**Why a phone app.** The Mac app only helps if I'm looking at the Mac. I'd start a long task, pick up my phone while I waited, scroll, and forget the AI was doing anything. My phone is always with me, and it can buzz. So the phone app is for the moment you walk away. It's one product for two classes: the iPhone app is a **view-only** companion to the Mac app, a window, not a remote.

The Week 12 mockup (made-up data) copied the Mac's lanes:

![Week 12 mockup](../Week12/screenshots/01-tracks.png)

---

## Part 2 · Derby for iPhone, step by step

### 1 · Pick the work back up
> "alright lets continue work on the mobile app for derby" (Wed Dec 9, 9:08 AM)

- **Why:** the final was the next day.
- **What was made:** Claude found the app (Derby repo, branch `claude/vibrant-pasteur-hbap0m`) and checked it against my scope list. Pairing, live tracks and the relay were built. The buzz was built but never tried on a phone. Receipts and hide-names on the phone weren't done.

### 2 · Build on my Mac, not in the cloud
> "why cant u just make it a swift file didnt u do it last time" (2:57 PM)

> "i want to do 2 how do i do it" (3:38 PM)

- **Why:** the cloud session runs on Linux. It can write Swift, but it can't build it or run the Simulator.
- **Decision:** connect my Mac (Remote Control), so the app could be built in Xcode and checked in the Simulator before I saw it.

### 3 · Go in order: test it end to end first
> "1 tbh go in order" (3:41 PM)

- **Decision:** test end to end, then receipts, hide-names, slides.
- **What was made:** Derby for Mac was opened, the app built, and the Simulator paired through the online relay. My real chats appeared. One bug fixed: cloud Claude Code sessions showed as browser tabs. The ntfy buzz was turned on.

### 4 · Put it on my real iPhone
> "how do i open that file" (8:12 PM)

- Xcode installed the app, but my phone blocked it until I trusted my developer account (Settings › General › VPN & Device Management). I sent a screenshot of the Xcode error; after trusting it, the app opened.

### 5 · Pairing kept failing
> "what command do i use for thenpm run relay on my laptop" (8:16 PM)

> "Says can't reach Derby relay on reader.com. Is the relay running in this iPhone on the same Wi-Fi? And it is. So." (8:20 PM)

> "The code didn't work." (8:32 PM)

- **What wasn't working:** the pairing screen was out of date. It told me to run `npm run relay`, an old Wi-Fi-only step. The address box was actually empty: the grey "192.168…" was only placeholder text. The free Render relay was asleep, the app gave up after 10 seconds, and the error wrongly blamed Wi-Fi. Pairing codes live only in the relay's memory, so a restart lost them.
- **What was made:** the address now fills itself in with the online relay, the app waits up to a minute, and the message says the relay may be waking up. A fresh code worked.

### 6 · More interactive, more alive
> "For the sake of the class, should we add more interactivity in the app itself? Also, maybe we make the interface different. We make it look like a racetrack, so it's more alive, and then you can click on each horse around the racetrack. Or we can make it like an assistive touch, like dot thing that also shows up when you're like scrolling on your feed and stuff like that, because that's like mainly like solves the problem of when I'm waiting for my agent to finish, then I just go scroll and I forget that it's doing something. So" (8:35 PM)

- **Why, in my words:** "so it's more alive", and "when I'm waiting for my agent to finish, then I just go scroll and I forget that it's doing something."
- **The AssistiveTouch dot:** not possible. iOS doesn't let apps draw over other apps. The closest thing, a Live Activity in the Dynamic Island, needs Apple's paid push service. For now, the **ntfy buzz** is what reaches me while I scroll.
- **Decision:**
  > "Yes, it did. And you can go ahead and build." (8:36 PM)

  The phone was paired, so there was a safe version to fall back on. Then the oval racetrack was built in Swift: horses around an oval, tap a horse, haptics, and a Track/List switch.

### 7 · The oval didn't work for me
> "The whole track is actually kind of ugly. It just like doesn't look as natural. Doesn't feel like we're traveling as much. So I'm interested in what other layout ideas we can have for mobile, and then we pick one and we just do that. […] Also, like I want to know if like connecting it to your laptop only happens once or every time you open the app." (8:57 PM)

![The oval racetrack I turned down (chat names blurred)](./process/09-oval-racetrack.jpg)

- **Decision:** drop the oval and go back to the list for now. The oval code was kept as a backup.
- **Also made:** a study guide on how the code works, for questions in class.
- **Answer to my question:** pairing happens **once**. The key stays in the iPhone's Keychain.

The list it went back to:

![The lane list](./process/08-lane-list-app.jpg)

### 8 · See the layouts before choosing
> "Let me pick the layout first, then you can do the slides. Is there anything left for the iPhone app?" (9:06 PM)

> "i want to quickly preview them on a mock up on the laptop in mobile size pls" (9:07 PM)

- **Why:** I wanted to choose by looking, at phone size, not from a description.
- **What was made:** a mockup page with three layouts, live, using the same made-up chats. Buttons made a chat finish so I could compare how each layout reacts.

![The three layouts compared](./process/10-layouts-compared.jpg)

### 9 · A mix of 2 and 3
> "Or like I like a combination of 2 and 3, maybe 2 is like the overall view and 3 is how the list looks, and like I like the fact that you can slide through them like cards and maybe if you swipe up it's like the actual chat information." (9:11 PM)

- **Decision:** the home stretch on top as the overview, one big card per chat underneath to swipe through, and swipe up for that chat's details.

![The mix, mocked up first](./process/11-layout-mix-mockup.jpg)

### 10 · A yellow ring, so you know what to tap
> "Okay, I like the mixed layout. One thing is, like, when the horses are done, I think there should be a yellow ring around their numbers so that we know what to click on as users. So push that. I'll see it on my phone, and then let's make the slides. […]" (9:15 PM)

> "So actually do the slides after you do the other parts of the app that need to be built." (9:17 PM)

- **Why, in my words:** "so that we know what to click on as users."
- **What was made:** the mix, built in SwiftUI (`HomeView.swift`), with a yellow ring on the number of every horse that's your turn, haptics when you change cards or a chat finishes, and an app icon. I installed it on my iPhone, and it shows up there.

![The home stretch in the app (Simulator, made-up data)](./process/12-home-stretch-app.jpg)

![One chat's details (Simulator, made-up data)](./process/13-chat-details-app.jpg)

### 11 · The slides
> "[…] the slides should be answering what it is, and then how it started. So, like, as a Mac app, why I decided to make it an app, and then explaining like the different parts of the code, kind of like the study sheet, but like really high level. So most of it can be in my script, and then give me a script, and then I'll have the study guide next to me for questions." (9:15 PM)

- **What was made:** a 10-slide deck in the same racecourse look as my Mac deck, with few words on the slides and a full spoken script in the notes. The phone on the slides is drawn with made-up chats, so no real chat names appear.

![Slide 2: what it is](./process/14-deck-what-it-is.jpg)

![Slide 5: four stops](./process/15-deck-four-stops.jpg)

![Slide 6: the code, part by part](./process/16-deck-code-parts.jpg)

![Slide 7: what I changed for the phone](./process/17-deck-layouts.jpg)

### 12 · Readable text
> "The one thing about the slides is the white text. You can't really read it because of the sky, so maybe make it black. Yeah. And make it, yeah, that's pretty, it's fine." (10:35 PM)

- **What wasn't working:** my laptop is in dark mode, and the deck switched to its night colors, so the text turned cream on a pale sky.
- **What was made:** the deck now always uses its daytime colors.

---

## Options I turned down

| Option | What I said or why |
| --- | --- |
| Browser extension (Mac) | It only sees browser tabs. Half my chats are in Terminal and apps. |
| The notch (Mac) | No room on the Mac: one chat fit, not four. |
| Pill shapes A–D (Mac) | Settled on one horse with chats as dots around the edge. |
| The lane list (phone) | Clear, but I wanted it "more alive" (8:35 PM). Kept as a backup layout. |
| AssistiveTouch-style dot | Not possible on iOS. The ntfy buzz does that job for now. |
| The oval racetrack | "kind of ugly… doesn't look as natural. Doesn't feel like we're traveling as much" |
| 1 · The ground moves | Not chosen. I picked a mix of 2 and 3. |
| 2 · Home stretch alone | Kept as "the overall view" |
| 3 · One big horse alone | Kept as the cards: "I like the fact that you can slide through them like cards" |
| Home Screen widget | Only an idea. Without a paid account, iOS refreshes widgets only now and then. |

## Bugs and fixes

| Problem | Fix |
| --- | --- |
| Cloud Claude Code sessions showed a globe and "Claude" | A cloud place: cloud icon, "Claude Code" |
| "That address doesn't look right": the address box was empty | Fills in the online relay address |
| "Can't reach…": the free relay was asleep; the app waited 10 s and blamed Wi-Fi | Waits up to 60 s; the message says it may be waking up |
| "The code didn't work": codes are lost when the relay restarts | A fresh code right after waking it. Before class: open the relay once. |
| Oval: horses bunched up and faced backwards | Fixed, then the oval was dropped |
| Mockup: horses showed through the details sheet | Fixed |
| First SwiftUI build seemed stuck | It was only slow. It built on the second run. |
| Deck text unreadable in dark mode | Always daytime colors |

## What I tested myself

- Installed the app on my iPhone with Xcode, after trusting my developer account.
- Paired my phone: the empty-address error, then "can't reach", then a dead code, then it worked.
- Looked at the oval and turned it down.
- Compared the three layouts on my laptop, at phone size, and chose the mix.
- Installed the home-stretch version on my phone. It shows up there.
- Spotted the white text on the slides.
- **Not tested yet:** the ntfy buzz on my phone.

## Sources and references

- Course: [content-2026-itp](https://github.com/molab-itp/content-2026-itp), Weeks 11–14
- [ntfy](https://ntfy.sh): free notification app and service, for the buzz
- [Render](https://render.com) free web service: hosts the relay
- My own project files: the scope and status notes, Derby's design rules, the design system (fonts, colors, horse and rider sprites), and the Derby for Mac deck and script
- Design inspiration: my Pinterest moodboard of old racing posters and screen prints; the iPhone Dynamic Island, for the Mac pill and the phone's "next"
- The iOS limits above (no drawing over other apps; Live Activities need the paid account's push service; free installs last 7 days) came from the AI's explanations in the chat, not from a document I read.

Written with AI assistance (Claude Code).

## What's next

- Test the buzz on my phone.
- Dynamic Island and Lock Screen (Live Activities), once I have the paid developer account.
- Receipts on the phone, with real numbers.
- TestFlight, so friends can install it without Xcode.
