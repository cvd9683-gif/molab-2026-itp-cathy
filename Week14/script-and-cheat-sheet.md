# Derby for iPhone: script and cheat sheet

Deck keys: → next · ← back · **F** full screen · **N** shows the script under the slides.

---

# Part 1: Script

## 1. Title

Hi, I'm Cathy.
This is Derby for iPhone.
It tells you which of your AI chats is waiting on you, even when you're away from your laptop.

## 2. What it is

So what is it?
Every AI chat I have open on my Mac shows up on my phone as a horse.
The horse runs while the AI is working.
When it's done, it reaches the finish line, its number gets a yellow ring, and my phone buzzes.
Then I know it's my turn, and which chat it is.

*(Point at the phone.)*
Up top is the whole race. Down here is one card per chat. I swipe through them,
and if I swipe up, I get the details for that chat.

## 3. How it started

This started as a Mac app, for my other class.
I usually have Claude Code, Claude, Grok and ChatGPT all going at once.
Each one takes a while, so I'd start another, and then lose track of which one was done.
So I built Derby for Mac. It follows all of those chats,
and shows them as a little horse race at the top of my screen.

## 4. Why a phone app?

But here's what kept happening.
I'd start a long task, and while I waited, I'd pick up my phone.
Scroll for a bit. And forget the AI was even doing anything.
The Mac app can't help me if I'm not looking at the Mac.
But my phone is always with me, and it can buzz.
So the phone app is for the moment you walk away.

## 5. How it works

Here's how it works, in four stops.

One: the chat. Each AI tool tells Derby when it's working and when it's done.
Claude Code actually calls Derby itself when it starts and stops.

Two: Derby on my Mac collects all of that into one list.

Three: the Mac sends a tiny summary to a small server I put online, called the relay.
Just each chat's name and its state. Never what I or the AI wrote.

Four: the phone asks the relay, "anything new?"
and the relay holds that question open until something changes, so it feels live.

## 6. The code, part by part

Here are the four parts of the code.

The hub is Node, running on my Mac. There's one function that's basically the privacy line:
it decides the five things that are allowed to leave my laptop.

The relay is also Node, on Render's free plan. Think of it as a mailbox.
It only keeps the latest board, in memory. It also handles pairing:
I type a six-letter code once, and the phone gets a key.

The phone is SwiftUI. It saves that key in the iPhone's Keychain, so I only pair once.
Then, while the app is open, it keeps asking the relay for new boards and redraws the race.
It's a window, not a remote. It only reads.

And the buzz: when a chat turns yellow, the Mac sends one line to ntfy, a free notification app.
That's how my phone buzzes even when Derby is closed.

## 7. What I changed for the phone

On the phone, the layout took a few tries.

First I just copied the Mac: one lane per chat, in a list.
It worked, but I wanted it to feel more alive.

Then I tried an oval racetrack, with horses going around.
Honestly, it looked kind of ugly. It didn't feel natural, and it didn't feel like we were traveling.

So I mocked up a few layouts side by side, at phone size on my laptop, and picked a mix of two.
The home stretch on top, looking up the track, so the horses run away from you toward the finish.
Then one big card per chat underneath, that you swipe through,
and you swipe up for details.
And when a horse finishes, its number gets a yellow ring, so you know what to tap.

## 8. What's next

What's next.
I'd love the horse to live in the Dynamic Island and on the Lock Screen.
But updating those while the app is closed needs Apple's push service, and that needs the $99 developer account.
So for now, the buzz comes through ntfy.
I also want the receipts from the Mac on the phone, so you can see where your tokens went.
And TestFlight, so other people can install it without Xcode.

## 9. Live demo

**Before class:** Derby for Mac running. Open `derby-relay.onrender.com` once to wake the relay. Phone shows "Linked to your Mac." ntfy installed and subscribed; send one test buzz. Mirror the phone (QuickTime › File › New Movie Recording › pick the iPhone).

Okay, here it is for real.

*(On the Mac, send Claude Code a short message, like "write a haiku about horses.")*
On my phone, a horse leaves the gate and starts running.

*(Wait for Claude to finish.)*
It reaches the finish, the number gets the yellow ring, and my phone buzzes.

*(Swipe to its card, then swipe up.)*
And here's that chat: what it is, and where it lives on my Mac.

*(If it doesn't connect: "The free server is asleep. It takes a minute to wake up." Then show the Simulator with `-demo 1`, or skip ahead.)*

## 10. Thank you

That's Derby for iPhone. Thank you!
Happy to take questions.

---

# Part 2: Cheat sheet

## The 30-second version

"Derby on my Mac already knows the state of every AI chat: working, or waiting on me. Every time that changes, the Mac sends a tiny summary, just the chat's name and its state, to a small server I put online, the relay. The phone asks the relay 'anything new?' and holds the question open, so it hears back the moment something changes. When a chat becomes my turn, the Mac also sends one line to ntfy, and that's the buzz. No chat text ever leaves my Mac."

## The four stops

| Stop | What it is | Line to say |
| --- | --- | --- |
| 1. Your chat | Claude Code uses **hooks** (it calls Derby when it starts and stops). ChatGPT and Claude in the browser: the **Chrome extension** reads the page. The Claude and Grok apps: the Mac reads their windows through **macOS Accessibility** | "Derby listens to each tool in the way it can" |
| 2. The hub (Mac) | Node. Keeps the full picture. Makes a small **board** for the phone | "This function is the privacy line" |
| 3. The relay | Node on **Render's free plan**. Keeps only the latest board, **in memory** | "The relay is a mailbox" |
| 4. The iPhone | **SwiftUI**, view-only. `Relay.swift` long-polls while the app is open | "A window, not a remote" |

## Numbers to remember

- **5 fields** leave the Mac: name, service, state, where it lives, when the reply started (`boardOf()` in `hub/relay.mjs`)
- **25 seconds:** how long the relay holds the phone's "anything new?" question open (the long poll)
- **6 letters:** the pairing code. It works **once, for 10 minutes**. After **10 wrong tries**, the phone waits 10 minutes
- **60 seconds:** how long the app waits for the sleeping relay to wake
- **~15 minutes:** idle time before Render's free relay falls asleep
- **7 days:** how long a free Apple account's install lasts
- **$99:** the paid developer account needed for real push, the Dynamic Island, and TestFlight

## Pairing

You pair **once**. The relay gives the phone a key, and the phone keeps it in the **iOS Keychain** (the phone's locked drawer for secrets). You'd only pair again if you tap "Unpair this phone," unpair from the Mac, or delete the app. Keys are **signed**, so the relay can check them after a restart without remembering anything.

## What travels and what never does

| Leaves the Mac | Never leaves the Mac |
| --- | --- |
| Chat name ("Trip planning", or "Claude chat 1" with Hide names) | My prompts and the AI's replies |
| Service and where it lives (Claude Code, in Terminal) | Files, steps, permissions |
| State and when the reply started | Allow / Deny / End (Mac only) |

Claude Code chats send the **folder name**, not my first message. That's why one row says "cathydoss": that chat runs in my home folder.

## The horse

- At the gate: **idle**. Galloping: **working**. At the lit post with a **yellow ring**: **your turn**.
- The horse moves by **time since the reply started**, never by "progress." The AI can't say how close it is to done, so Derby doesn't pretend.

## My design story (in my own words)

1. The **list** worked, but I wanted it "more alive."
2. I wanted an **AssistiveTouch-style dot** over my feed, because "when I'm waiting for my agent to finish, then I just go scroll and I forget." iOS doesn't let apps draw over other apps, so the **ntfy buzz** does that job.
3. The **oval** was "kind of ugly… doesn't look as natural. Doesn't feel like we're traveling."
4. I looked at **3 layouts at phone size**, side by side, and chose my own mix: **2 as the overview, 3 as the cards**, and swipe up for details.
5. The **yellow ring** is there "so that we know what to click on as users."

## Bugs I hit myself (and fixed)

- The address box looked filled in, but the grey text was only a placeholder → it now fills in the online relay address
- "Can't reach the relay" blamed Wi-Fi, but the free server was asleep → the app waits 60 seconds and says so
- A pairing code stopped working → codes live in the relay's memory and are lost when it restarts; make a fresh one after waking it

## Questions you might get

**Why not real push notifications or the Dynamic Island?**
Both need Apple's push service, which needs the $99 account. I use a long poll while the app is open, and ntfy, which already has push, for the buzz.

**Why can't the phone just talk to the Mac?**
They're usually on different networks, and a laptop doesn't accept incoming connections from the internet. The relay is the meeting point both can reach.

**What if the Mac is off or asleep?**
The relay keeps the last board it got, and the phone shows that. Nothing new arrives until Derby on the Mac is running again.

**Why did pairing fail at first?**
Render's free plan puts the relay to sleep after about 15 minutes. Waking takes up to a minute, and codes are lost on a restart. Now the app waits and says so. Before a demo, I open the relay's address once.

**How does it know Claude is working?**
For Claude Code, hooks run when you send a message (working) and when Claude stops (your turn). Other chats are read from the page or the app window.

**Why does the horse move if it doesn't know progress?**
Distance is time since the reply started, on a curve that slows down and never reaches the finish by itself. Only "your turn" puts the horse at the post.

**Can I answer or end a chat from the phone?**
No, on purpose. The phone is a window, not a remote. Allow, Deny and End stay on the Mac.

**Did you use AI to build it?**
Yes, Claude Code. I directed it: I tested on my own phone, found the bugs, rejected the oval, and chose the layout and the yellow ring. Every prompt is logged in my repo.

**Can someone else try it?**
Yes. Open the Xcode project and run it with `-demo 1` for a made-up session. No Mac app needed. Steps are in my Week 13 README.

## If the demo breaks

| What happens | What to do |
| --- | --- |
| "Can't reach the relay" | "The free server is asleep, it takes a minute." Wait, or switch to the Simulator with `-demo 1` |
| The app won't open on the phone | The 7-day install ran out. Show the Simulator instead |
| No buzz | Say what should happen, then show the yellow ring on screen |
| The phone shows the older list | Tap the card with the yellow border instead of swiping up |
