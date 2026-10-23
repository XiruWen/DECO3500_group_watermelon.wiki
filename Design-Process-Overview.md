• Link to your poster & promotional material up front
• Link to the prototype + deploy/login instructions
• Summary — the problem/opportunity and how you addressed it
• Process — how you tackled it, with images/captions, evolution of ideas, limitations, relevant theory
• Who did what
• ~1,000 words plus images (references excluded, any consistent style, can link to additional
supplementary documentation/appendices as needed)

## Poster and promotional material
<p align="center">
  <img src="https://github.com/user-attachments/assets/92e57f1e-f486-4565-b19c-f4bb846262db" width="500">
</p>

## User research findings (Xiru Wen)
We ran 15 interviews, a music club member, three creators, and one music app planner. Four things came up every single time.

One, people choose music by the moment, by their mood, the weather, what they're doing, not by a fixed taste. Two, a song sticks to a place once something happens there, a bus stop, a park, even a lift. Three, a trace is only trusted if there's a person and a reason behind it. Without that it's just an algorithm, and anonymity actually makes people more curious. Four, people want to reply to a trace but often don't, because replying is effort or awkward, and that reply is the moment that matters.
### Interview Keywords + key findings

<table>
<thead><tr><th>Theme</th><th>Keyword</th><th>Meaning / evidence</th><th>Design guidance</th></tr></thead>
<tbody>
<tr><td rowspan="2">Contextual computing</td><td>Moment-driven</td><td>People pick by mood, weather, what they're doing, not a fixed taste<br><em>"Sunny weather makes me want happier music, while rainy weather makes me more likely to choose something calm." (T1_XiruWen)</em></td><td>Each echo carries a mood and scene tag</td></tr>
<tr><td>Ambient sound memory</td><td>Stairwell stamping, café grinder: non-music sounds are the real place anchors, no song needed<br><em>"I don't have a song for that. It's the sound itself." (T1_Yiqin_Cai)</em></td><td>Let users record their own ambient sound, keep traces</td></tr>
<tr><td>Time-space matrix</td><td>Place-binding</td><td>A song sticks to a place once something happens there (lift, bus 66, park, lake)<br><em>"The place. Definitely the place. My mood changes every day but that bus stop doesn't." (T1_Yiqin_Cai)</em></td><td>Song pinned to a real spot on the map</td></tr>
<tr><td rowspan="3">Curation over algorithm</td><td>Human curation</td><td>A messy playlist proves a human chose it, and people love that<br><em>"That had to be a person. No normal algorithm would do that." (T4_CristinaZhang)</em></td><td>EchoVibe shared queue that shows who picked it</td></tr>
<tr><td>Discovery through people</td><td>Friends, communities, small venues; info is scattered<br><em>"Mostly through friends, small online communities, or sometimes when I hear something playing in a café or a small venue." (T2_LingjieRuan)</em></td><td>Place based distribution instead of algorithm feed</td></tr>
<tr><td>Creator discovery gap</td><td>Indie makers most worry about being found by the right people<br><em>"My biggest difficulty truly is how to let people who genuinely love this niche indie music discover me." (T3_JieWen)</em></td><td>Let creators drop tracks at meaningful places</td></tr>
<tr><td rowspan="2">Social, not social media</td><td>Person plus reason</td><td>A song with no name and no why is just an algorithm<br><em>"A song with nobody behind it... Otherwise it's the same as an algorithm to me." (T1_Yiqin_Cai)</em></td><td>Add a why line, anonymous but with context</td></tr>
<tr><td>Anonymous curiosity</td><td>A stranger's trace has zero social pressure, so people listen harder<br><em>"With a stranger I'd have no idea, so I'd actually listen properly to try and work it out." (T1_Yiqin_Cai)</em></td><td>Nickname and avatar only, no live location</td></tr>
<tr><td>Awareness to conversation</td><td>Want to reply but don't</td><td>They hold back because it's effort or awkward<br><em>"I thought about writing, 'No, it doesn't,' underneath it, but that seemed a bit rude, so I didn't." (T3_CristinaZhang)</em></td><td>One-step reply, like as icebreaker</td></tr>
<tr><td rowspan="2">Privacy and self-presentation</td><td>Leaving is performing taste</td><td>Dropping a song shows your taste and risks privacy (anyone can guess where I am)<br><em>"if I leave a song at my bus stop, and I'm there four times a week... anyone who wants to work out where I am can do it." (T1_Yiqin_Cai)</em></td><td>Leaving stays deliberate, allow edit and remove</td></tr>
<tr><td>Asymmetric use</td><td>People mostly lurk — taking more than they leave — and only drop traces in anonymous spots that aren't theirs<br><em>"I'd take from everywhere and leave things only in places that aren't mine." (T1_Yiqin_Cai)</em></td><td>Accept the imbalance, let people pick by anonymity</td></tr>
<tr><td>Cold start</td><td>Persistence is trust</td><td>If a trace vanishes, the app feels dead<br><em>"If there was nothing there, I'd assume it was empty everywhere." (T1_Yiqin_Cai)</em></td><td>Seed local echoes, keep density within campus</td></tr>
</tbody>
</table>


### Social & Mobile Computing mapping

| Course concept | What the research shows | How EchoSpot answers |
|---|---|---|
| **Time-space**: same vs different time, same vs different place, makes four cases. A phone app is most useful for "different time, same place" (you see what someone left after they're gone) | Parties are same time same place; but lift songs and bus 66 songs are found "different time, same place" | EchoSpot's main mode sits in that "different time, same place" cell, where tech actually earns its keep |
| **Awareness to conversation to mutual learning**: first you notice a trace, then you reply, then over time the trace builds into shared memory | Many traces get seen but not answered, the conversation step breaks | We add the reply step on purpose, so an echo can go from noticed to answered |
| **Contextual computing**: the app should know the "here and now" background, not just a GPS pin | Mood, weather, what you're doing | We treat context as atmosphere plus the moment, not coordinates; so an echo carries a mood tag and a why line |
| **Social, not social media**: real human interaction, not another platform to grow followers and a persona | People want anonymity, they don't want to be friends with the barista | No profile, no follows, no feed; the social unit is a place, not a person |

## Clear experience requirements (Jie Wen)

### Design Goal

EchoSpot aims to turn individual music listening in everyday places into a **shared, low-pressure and context-aware social experience**.

Instead of recommending music only based on fixed listening preferences, EchoSpot connects music with the user's **current place, mood and situation**, allowing people to discover traces left by others at meaningful physical locations.

---

### From Research Findings to Experience Requirements

Our experience requirements were developed directly from the user research findings.

| Research Finding | Experience Requirement |
|---|---|
| **Moment-driven** — people choose music based on mood, weather and what they are doing at that moment. | **ER1:** Music discovery should reflect the user's current context rather than only their fixed music taste. |
| **Place-binding** — songs become strongly connected to places where something happened. | **ER2:** Music traces should feel meaningfully connected to real physical locations. |
| **Human curation** — people value music selected by real people rather than only algorithms. | **ER3:** Music discovery should feel human-curated rather than like another algorithmic recommendation feed. |
| **Person plus reason** — a song without a person or reason can feel like an algorithm recommendation. | **ER4:** Each Echo should provide enough human context to show who left it and why. |
| **Anonymous curiosity** — traces from strangers can create curiosity with less social pressure. | **ER5:** Users should be able to discover other people's traces without being forced into direct social relationships. |
| **Want to reply but don't** — people often want to respond but stop because it feels awkward or requires effort. | **ER6:** Responding to an Echo should be quick, lightweight and low-pressure. |
| **Leaving is performing taste** — leaving music can reveal personal taste and potentially location information. | **ER7:** Users should remain in control of what they share and should not expose unnecessary personal information. |
| **Persistence is trust** — if traces disappear, the application can feel inactive or unreliable. | **ER9:** Echoes should remain persistent enough for locations to feel active and socially meaningful. |

---

### Key Experience Qualities

Based on these requirements, the EchoSpot experience should:

- connect music discovery with the user's **current context and mood**;
- make music feel connected to a **real physical place**;
- support **human-curated discovery** rather than only algorithmic recommendation;
- provide a **person and reason** behind each Echo;
- maintain **anonymous and low-pressure social interaction**;
- make reactions or replies **quick and lightweight**;
- protect **privacy and user control**;
- maintain persistent traces so locations feel **active and trustworthy**.

---

### What Still Needs to Be Validated

Although these requirements are grounded in our interviews, several experience qualities still need to be tested through the prototype:

- whether mood and contextual information actually make music discovery feel more relevant;
- whether attaching an Echo to a physical place adds meaningful value;
- whether a nickname and a short reason are enough to make the Echo feel human;
- whether anonymity creates curiosity without making users uncomfortable;
- whether one-step reactions reduce the awkwardness of responding;
- whether users feel comfortable leaving location-linked traces;
- whether persistent Echoes make a location feel more active and trustworthy.

---

### Design Implications

These requirements currently guide several EchoSpot design decisions:

- **Mood / scene tags** → support moment-driven discovery;
- **Location-based Echoes** → support place-binding;
- **Nickname + short reason** → provide human context;
- **No detailed social profile or live location** → reduce social pressure and protect privacy;
- **Like / lightweight reply** → reduce the effort of responding;
- **Edit / remove controls** → support user control;
- **Persistent Echoes** → help places feel socially active.

The requirements will continue to be refined after prototype evaluation.

**Full requirements document:**  
[Experience Requirements](https://github.com/XiruWen/DECO3500_group_watermelon/blob/main/design/requirements.md)

## Early prototype (Yiqin Cai)
Four concepts and function diagram
| | |
|---|---|
| <img src="https://github.com/user-attachments/assets/6e36b518-3004-4db0-97fa-52cb4032823f" width="400"> | <img src="https://github.com/user-attachments/assets/c2c7b44d-4962-4406-abab-85c133190df4" width="400"> |
| <img src="https://github.com/user-attachments/assets/d02d2e10-c816-44b7-97a4-07c03bc50d24" width="400"> | <img src="https://github.com/user-attachments/assets/f10383fe-d3f7-4e23-bfdc-bbae1fc54a96" width="400"> |


**From three ideas to four interaction concepts**

Our proposal ended with three content ideas:

- **Sound Trace**: leave a track at a spot.
- **Mood Marks**: a track tagged with a mood.
- **Place Mixtape**: one growing playlist per place.

The interviews then showed that a song sticks to a place once something has happened there, and that a trace is only trusted when it stays and has a person behind it. That shifted our question from *what* is left to *how someone finds it while standing there*. These four sketches explore different answers.

**Concept A: AR Camera.** The user points the phone camera at a place. Music left by others floats where it was dropped, and marker size shows distance. Aiming the reticle at a marker plays it, and tapping + drops a track where the user is standing. This is the most literal version of "music in a place." However, it asks people to hold a camera up in public, outdoor AR positioning is unreliable, and it is hard to prototype convincingly on the web.

**Concept B: NFC Tag.** A physical tag is fixed at a location. Holding the phone close opens that spot's playlist, with no searching, and the user can add a track there. Presence is guaranteed: you have to be there to hear it. The limitation is that echoes can only exist where we have installed tags, with the venue's permission. People could not leave something at their own bus stop or lift.

**Concept C: Live Map.** A map shows pins for tracks other people left nearby. A dashed ring marks how far the user can reach, and grey pins are too far away to open. Selecting a pin opens a preview card, and + drops a track at the user's position. This concept supports both awareness (what is around me) and the rule of being there (what I can actually play). It also uses a familiar map pattern that works on any phone.

**Concept D: Zone Playlist.** There is no map. The app detects the zone the user is in and shows its place name instead of coordinates, along with one shared playlist, newest first. Anyone inside the zone can add a song, and older tracks fade or expire so the zone keeps changing. This is Place Mixtape in its purest form and gives the strongest sense of "we were all here." However, zones are coarse, and expiring tracks conflicts with what participants told us: *"If there was nothing there, I'd assume it was empty everywhere."*

**What we took forward.** We built on **Concept C** and carried parts of the others into it:

- **Grey "too far" pins** became distance-locked playback.
- **From D**: the place name and the shared spot became a place name on the drop screen and a thread of echoes left close together.
- **From B**: "you have to be there" became a core rule. NFC returned at the tradeshow as a way for visitors to open EchoSpot on their own phones.


Early prototype

<img src="https://github.com/user-attachments/assets/e27636f6-5723-4088-a2d8-f11c3d8a078b" width="800">

**Early prototype (v1).** The first working version turned Concept C into a mobile web app, built with Leaflet and OpenStreetMap.

- **The map.** It opens at city scale over Brisbane. Echoes appear as icon pins, and each icon reflects the echo's mood.
- **Nearby Echoes.** A side panel lists every echo inside an adjustable search radius (up to several kilometres). Each echo shows its title, the sharer's nickname, how long ago it was left, its distance and its likes, and can be played straight from the list.
- **Leaving an echo.** The **+** button drops a new echo at the user's position.
- **Testing aids.** A **Simulate location** toggle and a **Reset data** button make it possible to test without walking around. Demo echoes are generated so the map is never empty.
- **Identity.** There is no login. Every user starts as a nickname such as *Anonymous Traveler*.

This was enough to put in front of people, and round 1 evaluation exposed its gaps:

- **Location did not matter.** Anything within the radius could be played from anywhere, so the idea of having to be there was not in the software. The radius slider was replaced by distance-locked playback and a street-level map.
- **Titles were not enough.** A title alone did not tell a finder what they were about to hear. Echoes gained an audio-type label and a "why I left this here" note.
- **Likes were not enough.** A like was the only response possible. Replies and play counts were added.
- **The map was empty where people stood.** Demo echoes were scattered across the city, far from the user. They now cluster around the user's position.

See the [Prototype changelog](https://github.com/XiruWen/DECO3500_group_watermelon/wiki/Prototype-changelog) for each change and the finding behind it.


## Evaluation findings (Chuxin Zhang)

### Method

Six in-situ sessions were run with the v1 prototype in the real places it is designed for:
**three sharers** left an echo (Brisbane Jazz Club, UQ Lakes, the Route 199 stop on Adelaide
Street) and **three finders**, tested separately, arrived later and looked for one (the jazz
club, Brunswick Street Mall, outside the UQ Library). Participants thought aloud while using the
prototype and were then asked deliberately critical questions — when they would *not* want this —
rather than questions that invite approval. Features not yet built (distance-gated playback,
replying) were performed by the facilitator. Session records: [`evaluation/`](../tree/main/evaluation).

### Findings

**1. Being at the place is the value — and the radius slider gives it away.** All three finders
noticed the 1 km search radius and none widened it. *"If I drag the range farther out, then I'm
just browsing songs from random parts of Brisbane. I could do that in any music app."* (F3) Both
finders who engaged were 20–30 m from the drop point and stayed to hear the whole clip. Walking
to the place read as reward, not friction — but the prototype currently lets anyone play anything
within 5 km. **Supports ER2.**

**2. The title is carrying the whole experience, and it cannot.** Every finder chose an echo from
its title and icon alone. F2 expected a song, found nine seconds of humming, and stopped
exploring altogether — one mismatched expectation ended the session. All three asked for the same
missing thing: *"Tell me what kind of audio it is before I open it."* (F2) **Supports ER4.**

**3. People cannot share the music they mean to share.** S3 set out to leave a streaming track
and could not: *"The song is in Spotify, not in my Files app... I haven't had MP3s on my phone
for years."* The workaround — re-recording from a second phone — produced traffic noise, and both
S1 and S3 raised copyright and performer consent unprompted. **Affects ER7.**

**4. The response loop stops at a heart.** Finders wanted to answer, but in one gesture and at
arm's length: *"If there were a reply option, I might leave another jazz track. I don't need to
contact them properly."* (F1) Sharers wanted the same shape of reply and no direct contact — and
said silence would end their contribution: *"If I left two or three and there was never any
reaction at all — not even a play count or a like — I would probably stop."* (S1) **Supports ER6.**

**5. Identity is settled; context is not.** All six wanted a nickname and none wanted a real name.
For the finders, identity was not what was missing: *"A stranger's name doesn't change the
recording. A short note about why they left it would help more than their identity."* (F2)
**Supports ER5.**

### What we are changing

| Priority | Change | From |
|---|---|---|
| 1 | Playback unlocks on arrival; default radius in tens of metres; remove the kilometre slider | Finding 1 |
| 2 | An echo references a track instead of hosting an audio file | Finding 3 |
| 3 | Audio-type label, the real track name, and a required "why I left this here" note | Findings 2, 5 |
| 4 | One-tap reply with a track; play count visible to the sharer | Finding 4 |
| 5 | Place name instead of latitude and longitude at the drop screen | All three sharers |

### Limitations and next round

Six participants, one session each, recorded from field notes rather than verbatim. Sharers and
finders were tested separately, so no single echo was followed from the person who left it to the
person who answered it, and one device was used throughout. The next round
([`evaluation/test-plan.md`](../blob/main/evaluation/test-plan.md)) runs in pairs on two devices
once the arrival gate exists, and closes the loop by returning to the sharer with whatever the
finder did.

## Functional prototype (Lingjie Ruan)

We developed a functional prototype of **EchoSpot** to demonstrate the core location-based music sharing experience. Users can discover audio echoes around their current location through an interactive map and adjust the search radius to explore nearby content.

<img width="1467" height="710" alt="截屏2026-09-21 下午7 31 58" src="https://github.com/user-attachments/assets/8e4abbe4-bdbb-4c52-af41-0aa530d6c7ae" />

*Figure 1. EchoSpot displays nearby audio echoes based on the user's location.*

Users can also leave their own echo at their current location by uploading an audio file or recording audio directly. Each echo can include a title and mood, allowing other users to discover and listen to it later.

<img width="704" height="634" alt="截屏2026-09-21 下午7 35 26" src="https://github.com/user-attachments/assets/71e353fb-fe5f-4e55-a1e8-ec35143ead8c" />

*Figure 2. Users can upload or record audio and leave an echo at their current location.*

A simulated location mode is included for testing the location-based interaction without physically travelling to different locations. The current prototype stores data locally in the browser and is mainly used to demonstrate and test the core interaction.
