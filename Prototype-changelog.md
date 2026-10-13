# Prototype changelog

What changed between versions of the EchoSpot prototype, and the evidence behind each change.
Every entry answers the same question: *what did we learn that made this necessary?*

Live prototype: <https://xiruwen.github.io/DECO3500_group_watermelon/EchoSpot/>
Source: [`EchoSpot/`](https://github.com/XiruWen/DECO3500_group_watermelon/tree/main/EchoSpot)

---

## v1 — 14 September 2026 · Yiqin Cai

The first working prototype: a map of nearby echoes, recording or uploading audio to leave one,
mood and genre tags, a nickname and avatar, likes, and locally generated demo content so a new
user never sees an empty map.

**What it let us learn.** It was enough to put in front of people, which is the only thing a
first prototype has to be. It also exposed a gap between the concept and the build: an echo
could be played from anywhere inside a 5 km radius, so "you have to be there" — the idea the
whole project rests on — was not actually in the software.

---

## v2 — 13 October 2026 · Xiru Wen

Built directly from the round 1 evaluation ([`evaluation/findings.md`](https://github.com/XiruWen/DECO3500_group_watermelon/blob/main/evaluation/findings.md)).

| Change | The finding behind it |
|---|---|
| **Playback gated by distance**, with a short preview from further away | All three finders refused to widen the search radius. *"If I drag the range farther out, then I'm just browsing songs from random parts of Brisbane. I could do that in any music app."* (F3) |
| **Streaming links** as an alternative to audio files | A sharer set out to leave a Prince track and could not: *"The song is in Spotify, not in my Files app... I haven't had MP3s on my phone for years."* (S3) |
| **Audio type** label and a **"why I left this here"** line | One finder expected a song, found nine seconds of humming, and stopped exploring altogether. *"Tell me what kind of audio it is before I open it."* (F2) |
| **Reactions and one-tap replies**, no direct messaging | Both sides wanted to answer in one gesture and refused private contact. *"I don't need to contact them properly. That would be too much for a stranger."* (F1) |
| **Play counts** shown on an echo | *"If I left two or three and there was never any reaction at all — not even a play count or a like — I would probably stop."* (S1) |
| Responsive layout | The prototype had only been used on a laptop. |

---

## v3 — 13–14 October 2026 · Chuxin Zhang

v2 had the right rules but they were hard to find on a phone, and the map was empty wherever
you actually stood. v3 is about making the concept legible on the device it is meant for.

### The lock state now arrives before the tap

A locked echo looked identical to an unlocked one until you opened it and pressed play. Each
row now carries its own state — *you are here · full echo*, *9 s preview · walk 57 m to
unlock*, or *opens in Spotify* — and the echo card leads with the distance banner and a
**Take me there** button that opens directions. A locked echo offers a walk, not a dead end.
The card keeps updating as you move, so the moment you cross 50 m the player opens up.

### Demo echoes cluster around wherever you are

Opening the app at UQ showed nothing at all: demo content had been scattered 60–2800 m from
wherever the app first ran. Echoes are now placed around the person — three within arm's
reach, the rest within a short walk — and more are added if you open the app somewhere with
nothing within 400 m. A visitor standing at our tradeshow stall gets content either way.

### The map opens on the block you are standing on

It used to open at city scale. It now opens at street level with a 300 m default radius, and
zooming out stops at roughly 800 m across. A ◎ button returns you to your position.

### A tab bar instead of one crowded screen

The map, the list and your own echoes were competing for a single screen through a drawer
that always took up space. Each is now a page: **Map · Nearby · ＋ · You · More**, with the
drop button centred. Nearby's badge counts what is playable from where you stand.

### You: the other half of the loop

A sharer could never see what happened to what they left. The **You** page shows the echoes
you left, how many times each was played, and what came back. This is the signal S1 said they
needed in order to keep leaving echoes at all.

### Echoes that share a spot

Every echo card now lists other echoes left within 60 m of it. A place accumulates a thread —
which is the social unit this project argues for — **without anyone getting a profile or a
visible location history**, a line the [Ethical Considerations](https://github.com/XiruWen/DECO3500_group_watermelon/wiki/Ethical-Considerations)
page commits us to.

---

## Still open

| Gap | Why it matters |
|---|---|
| Echoes are stored in the browser only (IndexedDB) | Two devices cannot see each other's echoes. Multi-user interaction is currently demonstrated by handing one device over. Shared storage is the next piece of work, and the teaching team asked about it three times at the Week 9 stand-up. |
| Round 2 evaluation not yet run | [`evaluation/test-plan.md`](https://github.com/XiruWen/DECO3500_group_watermelon/blob/main/evaluation/test-plan.md): paired sessions on two devices, closing the loop by returning to the sharer with whatever the finder did. |
| Audio files can still be uploaded | The content-rights position is that released music travels as a link. Uploading is still possible, with a consent checkbox. |
