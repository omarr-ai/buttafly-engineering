<p align="center">
  <img src="assets/banner.svg" alt="Buttafly. Engineering notes on a social app for real life." width="100%">
</p>

# Buttafly: engineering notes

Plans start in a group chat, the event sits in a story, the address arrives as a screenshot, and someone still has to ask who's coming.

**Buttafly is a social app that keeps all of it in one place:** the people, the plan, the map, the door and the memories afterwards. I'm its CTO, and I built the app: the mobile client, the backend, the real-time layer, the AI assistant and the web dashboards.

It has taken more than six months of work so far, and 1,836 commits.

The product's source code is private. This repository explains how it works, which problems were hard, and what I traded away to solve them.

[Website](https://buttafly.com) · [About me](https://github.com/omarr-ai)

| Explore | Circles | Signals | Stories |
|:---:|:---:|:---:|:---:|
| <img src="assets/explore.jpg" alt="Explore: events in Doha that friends are going to."> | <img src="assets/circles.jpg" alt="Circles: private groups, each showing who is going to an event."> | <img src="assets/signals.jpg" alt="Signals: a short post, Coffee at Msheireb before work, join me."> | <img src="assets/story.jpg" alt="A story from a day out, with a reply box."> |

<sub>Real screens from the app, filled with sample people, events and numbers.</sub>

## What it does

| Part | What it's for |
|---|---|
| **Events** | Create an event, invite people, take RSVPs, and manage capacity, plus-ones and a waitlist |
| **Pass** | A personal entry pass, scanned at the door |
| **Explore** | A 3D globe that zooms from space to street level, showing events, places and friends |
| **Circles** | Private groups with chat, shared plans, and voice and video calls |
| **Signals** | Short posts about what you're up to, each with its own audience |
| **Memories** | Photos and moments, collected around the event they came from |
| **Concierge** | An AI assistant you can type or talk to, which finds events and prepares plans |
| **Business Suite** | A web dashboard where venues run events, their team and the door |

The app works in English and Arabic, including right-to-left layouts.

## How it's built

<p align="center">
  <img src="assets/architecture.svg" alt="Architecture: a mobile app and web dashboards talk to one modular backend, which uses a database, media storage, push notifications and AI models. " width="100%">
</p>

- **Mobile:** React Native and Expo, TypeScript, Expo Router, TanStack Query, Zustand, Reanimated
- **Backend:** NestJS, PostgreSQL with Prisma, and hand-written SQL where a query needs it
- **Real time:** Socket.IO for chat and presence, WebRTC for calls
- **Map:** MapLibre GL with a globe projection
- **Web:** Preact for the Business Suite, with no build step

**Why one backend and not many services?** I was building this alone. Splitting it up would have added network failures, deployments and version mismatches without solving a problem I had. The backend is one application divided into modules instead. The boundaries matter most where I expect change: chat, for example, sends its live updates through a small publishing layer, so the transport underneath can be replaced without rewriting chat.

## Four problems worth explaining

### 1. Privacy that holds on every screen

<img src="assets/event.jpg" alt="An event page. Fly low hides you from the guest list, and arrival detection tells the host you arrived, not where you are." width="270" align="right">

One event can appear on the map, in search, in a chat, on a profile and in an answer from the assistant. If each screen decides for itself who may see it, sooner or later one of them gets it wrong.

So the question "may this person see this?" is answered by shared rules instead of by each screen. Events have a visibility rule. Signals have a second one, for four audiences: everyone, friends, close friends or a single Circle. The rules run on the server, mostly inside the database query itself, so hidden content is filtered out before it reaches the app.

Sharing needed a rule of its own: **a repost can never reach a wider audience than the original.** Something posted to friends can be passed on to close friends, but not to everyone. A post made for close friends or for a Circle can't be reposted at all.

The same thinking reaches the event page. **Fly low** takes you off the guest list, while hosts and close friends still see you. With arrival detection, the host sees *Arrived*, never your location.

**The trade-off:** queries are longer and harder to write, and each new feature has to adopt the shared rules. In return, each rule has one place to check and one place to fix.

<br clear="right">

### 2. The last spot, and the busy door

<img src="assets/pass.jpg" alt="An entry pass. The code appears on the day of the event, and check-in unlocks at the door." width="270" align="right">

Two people tap "Going" on the last spot at the same moment. If the server reads the count, sees one spot left and then saves, both get in.

Buttafly makes the check and the claim a single step in the database: *take this spot only if there is still room.* One person succeeds, and the other is told the event is full.

The door has the same problem with less patience. Two staff members may scan the same pass, or one phone may resend a scan after losing its connection. Check-in is a one-way switch that only one scan can flip, so a guest is never counted twice. A repeated scan returns the first answer instead of creating a second entry.

The decision itself, such as *checked in*, *already inside*, *wrong event* or *on the waitlist*, is a pure function with no database access. That lets me test the awkward cases without setting up an event for each one.

**The trade-off:** the database does more of the work, and those few lines have to be exactly right. I prefer that to apologising to a guest at the door.

<br clear="right">

### 3. An assistant that can act, but can't make things up

A language model writes fluent sentences, including false ones. In a chat that's annoying. In an app that sends invitations and changes RSVPs, it's a real problem.

<p align="center">
  <img src="assets/assistant.svg" alt="How the assistant works: a request goes to the model, tools read real data, the person sees a card and says yes, and only then does the app act." width="100%">
</p>

<img src="assets/concierge.jpg" alt="Concierge asks which Circle to plan for and shows two events as cards." width="270" align="right">

Three decisions keep Concierge honest:

- **Facts come from tools, not from the model.** When it shows an event, the card is the exact result from the database. The model never retypes a name, a time or a number of guests.
- **Actions wait for a yes.** The assistant prepares an RSVP, an invitation or a new event as a card. The server checks that the person really agreed before anything happens, so the model can't approve its own suggestion.
- **It has no special powers.** An approved action goes through the same code as the button in the app, with the same permissions, limits and deadlines.

Some questions don't need a model at all. "What are my friends doing?" is answered directly from data. If the model is unavailable, a simpler rule-based assistant takes over in both languages.

**The trade-off:** one more tap before something happens, and more engineering around the model than inside it. I think that's the right balance for software that acts on someone's behalf.

<br clear="right">

### 4. Group calls without a media server

Calls are peer to peer: phones exchange audio and video with each other, not through a central media server. The backend introduces them and keeps track of who is in the call.

Direct connections break in untidy ways. Two phones may start negotiating at the same instant, so one side is chosen in advance to give way. When one person's connection fails, only that link is restarted and everyone else keeps talking. Their place is held for a short time instead of being given up at once.

**The trade-off:** every phone sends its audio and video to every other phone, so the cost grows quickly. I capped group calls at **6 people, 4 with cameras on**. That suits a group of friends. A bigger call would need a media server, and I'd rather have a clear limit than a call that slowly falls apart.

## The size of it

Measured from the code on the main branch in December 2026.

| | |
|---|---:|
| Commits, June to December 2026 | 1,836 |
| Lines of application code | about 406,000 |
| Lines of test code | about 36,000 |
| Automated test cases | about 2,500 |
| Mobile app screens | about 200 |
| Backend modules | 43 |
| API endpoints | over 900 |
| Data models | 86 |

<sub>Lines are non-blank and include comments. They leave out dependencies, bundled libraries, database migrations, and scripts that create sample data.</sub>

## Where it stands

Buttafly is **not in the app stores yet**. We're preparing for launch on iOS and Android.

Everything described above exists in the code today. Because the app hasn't launched, this page makes no claims about users, traffic or results.

## My role

I'm Omar, a self-taught software engineer in Amman, Jordan. I'm Buttafly's CTO and one of its three partners, and I'm responsible for the whole app, from the product's design to the code that runs it.

I'm happy to talk through any of these decisions in more depth. You can find me on [GitHub](https://github.com/omarr-ai).

---

<sub>© 2026 Buttafly. This repository contains documentation only. The product's source code is private.</sub>
