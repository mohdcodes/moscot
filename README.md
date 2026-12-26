<div align="center">

<img src="media/moscot-happy.png" width="190" alt="Moscot, a small round orange character, smiling">

# M O S C O T

### Your computer just got a best friend. And that friend has a whole crew.

**A living desktop companion that talks, listens, looks, clicks, types, browses, takes notes,<br>and calls 28 friends when the job is too big for one.**

![Windows first](https://img.shields.io/badge/Windows-first-E9692C?style=for-the-badge)
![Tauri 2](https://img.shields.io/badge/Tauri-2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-core-B7410E?style=for-the-badge&logo=rust&logoColor=white)
![Svelte 5](https://img.shields.io/badge/Svelte-5-FF3E00?style=for-the-badge&logo=svelte&logoColor=white)

[**Meet the team**](#-multitasking) · [**The Studio**](#-the-studio) · [**What it does**](#-just-ask) · [**How it works**](#-how-it-works) · [**Get access**](#-get-access)

🔒 **The code is private.** Want in? Email [**arbaazcode@gmail.com**](mailto:arbaazcode@gmail.com?subject=Moscot%20access)

</div>

![Five characters arrive, huddle, then work in five live browser previews along the top of the screen while the user keeps typing](media/multitasking.gif)

<div align="center"><sub>The real Moscot interface, played with sample tasks. <a href="media/multitasking.mp4">Watch it in full quality (MP4)</a></sub></div>

---

## 🌀 /multitasking

> **"Hey Moscot, go into multitasking mode and plan my weekend in Agra."**

One mascot is cute. **A team is unfair.**

### 1. It whistles. They come running.

![Characters appear in puffs of smoke, say hello, whisper in a circle and shout Aye aye, captain](media/multitasking-huddle.gif)

Moscot reads your request, decides how many helpers it needs, and calls them. If the jobs are alike, it makes **shadow clones of itself**, smoke and all. They huddle. They whisper the plan. **"Aye aye, captain!"** And off they go.

### 2. Everyone gets their own browser. You keep your desk.

| Working | Someone needs you |
|:---:|:---:|
| ![Five live previews in a frosted glass tray](media/multitasking-working.jpg) | ![One preview shows an orange dot and the words Needs you](media/multitasking-needs-you.jpg) |

- 🪟 **A real browser window each**, in your default browser if it's Chromium based (Brave, Chrome, Edge…)
- 🎥 **Live previews** in a frosted glass tray along the top of your screen
- 🖱️ **Their own pointers**, in their own colours. Your mouse and keyboard stay yours
- 🟠 **An orange dot** when one needs you, for example to sign in
- ➕ **"Fire another character…"** adds a helper while the rest carry on

### 3. Grab the wheel. Give it back.

![A preview grows into the full window, the user presses Take over, then Hand over, and it glides back](media/multitasking-take-over.gif)

Click a preview and it grows into the real window. **Take over** to drive. **Hand over** when you're done. The helper carries on from what's now on the page.

### 4. Your mascot is the judge.

It checks each result, reports back one by one, sends weak work back once, then puts everything into **one answer**.

---

## 🎨 The Studio

![A tour of the Studio: characters change, walk, talk, listen and get excited in their own scenes](media/studio.gif)

<div align="center"><b>29 characters.</b> Each with its own scene, colour, moves and voice. <a href="media/studio.mp4">MP4</a></div>

| Moscot | Bolt | Kit |
|:---:|:---:|:---:|
| ![Moscot in the Studio](media/studio-moscot.jpg) | ![Bolt in the Studio](media/studio-bolt.jpg) | ![Kit in the Studio](media/studio-kit.jpg) |
| **Rocket** | **Pebble** | **Commands** |
| ![Rocket in the Studio](media/studio-rocket.jpg) | ![Pebble in the Studio](media/studio-pebble.jpg) | ![The Commands section](media/commands.jpg) |

Pick one. Recolour it. Make it dance. **Throw it across the screen.** It gets dizzy. It forgives you.

---

## 💬 Just ask

No menus. No macros. Say it or type it.

| You say | Moscot does |
|---|---|
| *"Search Java 42 bobber on Pinterest and open 4 cool ones in new tabs"* | Browses, picks and opens them |
| *"Where in this paper do they explain attention?"* | Finds the place and draws a box around it |
| *"Watch this video and make notes"* | Notes with times, key points and a quiz from the captions |
| *"Write a LinkedIn post about my project"* | Drafts it, and **asks before posting** |
| *"Open the docs folder in VS Code"* | Opens it |
| *"Close all YouTube tabs"* | Closes them. *"Undo"* brings one back |
| *"Remind me at 5 to call mom"* | Reminds you, even after a restart |
| *"What did I copy?"* | Reads it, or describes the picture |

**Wake it your way:** click it, type to it, hold a key, hold the mascot, or call it by name.

<details>
<summary><b>⌨️ Slash commands</b></summary>
<br>

`/multitasking` `/do` `/look` `/explain` `/summarise` `/translate` `/focus` `/cook` `/study` `/reminders` `/studio` `/settings` `/help` and more. Type `/` in the chat to see them all.

</details>

---

## 🧠 How it works

No scripts per website. One loop for everything: **look, think, act, check.**

```mermaid
flowchart LR
    You([🗣️ You]) --> Quick{Simple?}
    Quick -- yes --> Do[⚡ Done on the spot,<br/>no AI needed]
    Quick -- no --> Brain[🧠 Brain<br/>picks a model for the job]
    Brain --> One[🖥️ Screen or web task]
    Brain --> Team[🌀 Team]
    One --> Loop[👀 Look → 💭 Think →<br/>🖱️ Act → ✅ Check]
    Loop -- not done --> Loop
    Team --> H1[Helper] & H2[Helper] & H3[Helper]
    H1 & H2 & H3 --> Judge[⚖️ Your mascot judges]
    Judge -- try again --> Team
    Judge --> Answer([💬 One answer])
    Loop --> Answer
```

- **It reads before it looks.** The page's own controls and text come first; pictures are for when words aren't enough.
- **The right model for the job.** Small, cheap models by default, bigger ones only when needed. Bring your own key.
- **It knows when it's stuck.** It tries another way, then asks you, then picks up where it left off.

---

## 🛡️ Powerful, with manners

| | |
|---|---|
| ✋ **Asks first** | Before sending, posting, paying or deleting |
| 🔑 **Never types passwords** | Those, payments and "are you human?" checks are yours |
| 🚫 **Never-touch list** | Choose apps Moscot stays out of |
| 🧱 **Web pages can't boss it around** | What's written on a page is information, never an order |
| 🔇 **Mute means mute** | By hand or by voice, and it goes deaf when the screen locks |
| 🗑️ **Your data is yours** | See it, export it, delete it |

---

## 🔑 Get access

Moscot's code is private for now. This page is the tour.

**Want to try it, build on it or work on it with us?** Send an email to [**arbaazcode@gmail.com**](mailto:arbaazcode@gmail.com?subject=Moscot%20access) with:

- your name and GitHub username
- what you'd like to do with Moscot

---

## 🗺️ Where it's at

Moscot is young and moving fast.

- ✅ Mascot, voice, chat, Studio, screen tasks, web tasks, video notes
- 🧪 **`/multitasking` is brand new.** Sites with robot checks can still slow the team down
- 🍎 **Mac:** the code builds there, but controlling other apps is Windows only for now
- 🔜 A live whiteboard that draws while you talk, painting in Paint, and Word, Excel and PowerPoint

<div align="center">

<br>

<img src="media/moscot-excited.png" width="130" alt="Moscot, excited">

### Stop using your computer alone.

**⭐ Star it if it made you smile.**

</div>
