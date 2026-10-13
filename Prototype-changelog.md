# Prototype changelog

How the prototype changed, and what we learned that made each change necessary.

Live prototype: <https://xiruwen.github.io/DECO3500_group_watermelon/EchoSpot/>
Source: [`EchoSpot/`](https://github.com/XiruWen/DECO3500_group_watermelon/tree/main/EchoSpot)

---

## Iteration 1 — a prototype we could put in front of people

A map of nearby echoes, recording or uploading audio to leave one, mood and genre tags, a
nickname and avatar, likes, and locally generated demo content so the map is never empty.

It was enough to test with, which is all a first prototype has to be. It also exposed a gap
between the concept and the build: an echo could be played from anywhere inside a 5 km radius,
so "you have to be there" — the idea the whole project rests on — was not actually in the
software.

---

## Iteration 2 — built from the round 1 evaluation

Six in-situ sessions produced seven findings ([`evaluation/findings.md`](https://github.com/XiruWen/DECO3500_group_watermelon/blob/main/evaluation/findings.md)).
Five of them became changes.

| Change | The finding behind it |
|---|---|
| **Playback gated by distance**, with a short preview from further away | All three finders refused to widen the search radius. *"If I drag the range farther out, then I'm just browsing songs from random parts of Brisbane. I could do that in any music app."* |
| **Streaming links** as an alternative to audio files | A sharer set out to leave a Prince track and could not: *"The song is in Spotify, not in my Files app... I haven't had MP3s on my phone for years."* |
| **Audio type** label and a **"why I left this here"** line | One finder expected a song, found nine seconds of humming, and stopped exploring altogether. *"Tell me what kind of audio it is before I open it."* |
| **Reactions and one-tap replies**, no direct messaging | Both sides wanted to answer in one gesture and refused private contact. *"I don't need to contact them properly. That would be too much for a stranger."* |
| **Play counts** on an echo | *"If I left two or three and there was never any reaction at all — not even a play count or a like — I would probably stop."* |

---

## Iteration 3 — making the concept legible on a phone

The rules were right but hard to find on the device the concept depends on, and the map was
empty wherever a person actually stood.

**The lock state arrives before the tap.** A locked echo looked identical to an unlocked one
until you opened it and pressed play. Each row now carries its own state — *you are here ·
full echo*, *9 s preview · walk 57 m to unlock*, or *opens in Spotify* — and the echo card
leads with the distance, plus a **Take me there** button that opens directions. A locked echo
offers a walk rather than a dead end, and the card keeps updating as you move.

**Demo echoes cluster around wherever you are.** Opening the app on campus showed nothing at
all: demo content had been scattered up to 2.8 km from wherever the app first ran. Echoes are
now placed around the person, a few within arm's reach, and topped up if you open the app
somewhere empty.

**The map opens on the block you are standing on.** It used to open at city scale. It now
opens at street level with a 300 m default radius, zooming out stops at roughly 800 m across,
and a ◎ button returns you to your position.

**A tab bar instead of one crowded screen.** The map, the list and your own echoes were
competing for a single screen through a drawer that always took up space. Each is now a page:
**Map · Nearby · ＋ · You · More**, with the drop button centred. Nearby's badge counts what
is playable from where you stand.

**You — the other half of the loop.** A sharer could never see what happened to what they
left. The You page shows the echoes you left, how many times each was played, and what came
back. This is the signal one participant said they needed in order to keep leaving echoes.

**Echoes that share a spot.** Every echo card lists other echoes left within 60 m of it, so a
place accumulates a thread. The social unit stays the place: nobody gets a profile or a
visible location history, which is the line the
[Ethical Considerations](https://github.com/XiruWen/DECO3500_group_watermelon/wiki/Ethical-Considerations)
page commits us to.

---

## Still open

| Gap | Why it matters |
|---|---|
| Echoes are stored in the browser only (IndexedDB) | Two devices cannot see each other's echoes, so multi-user interaction is currently demonstrated by handing one device over. Shared storage is the next piece of work. |
| Round 2 evaluation not yet run | [`evaluation/test-plan.md`](https://github.com/XiruWen/DECO3500_group_watermelon/blob/main/evaluation/test-plan.md): paired sessions on two devices, closing the loop by returning to the sharer with whatever the finder did. |
| Audio files can still be uploaded | Our content-rights position is that released music travels as a link. Uploading is still possible, behind a consent checkbox. |
