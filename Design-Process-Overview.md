## Poster and promotional material
<p align="center">
  <a href="https://github.com/XiruWen/DECO3500_group_watermelon/blob/main/promotional/EchoSpot_Poster_A2.pdf">
    <img src="https://github.com/user-attachments/assets/e9a0c0c8-4c48-44f7-9e53-6944ceb80c66" width="500" alt="EchoSpot tradeshow poster">
  </a>
</p>

<p align="center"><em>EchoSpot tradeshow poster (A2). Click the image to open the print PDF.</em></p>


### Prototype

**Live prototype:** https://xiruwen.github.io/DECO3500_group_watermelon/EchoSpot/
**Source:** [`EchoSpot/`](https://github.com/XiruWen/DECO3500_group_watermelon/tree/main/EchoSpot)


## Summary

People often connect a song with a place: a bus stop, a lift, a lake. Yet there is no way to leave music at that place for whoever comes next. EchoSpot lets a person leave a sound, an *echo*, at a physical spot. It can only be heard by someone who later stands within 50 m of it. Each echo carries a mood, an audio type and a short "why I left this here" note. Finders can answer with a like or a one-tap reply, without profiles or direct messages. The social unit is the place, not the person: EchoSpot supports "different time, same place" interaction between strangers who never meet.

We got here through 15 interviews, four concept sketches, a v1 prototype tested in six in-situ sessions, and two further iterations built from those findings. The result was exhibited at the Week 12 tradeshow.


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

# Clear Experience Requirements (Jie Wen)

## Design Goal

EchoSpot transforms individual music listening into a **shared, low-pressure, and location-based social experience**, connecting music discovery with users' current mood, activities, and physical surroundings.

## Key Experience Requirements

Based on user interviews, eight requirements were identified:

- **ER1 – Context:** Music discovery should reflect users' current mood and situation.
- **ER2 – Place:** Music traces should connect to meaningful physical locations.
- **ER3 – Human Curation:** Discovery should feel personal rather than algorithm-driven.
- **ER4 – Human Context:** Each Echo should include a nickname and short reason.
- **ER5 – Anonymity:** Users should explore others' music without social pressure.
- **ER6 – Lightweight Interaction:** Reactions and replies should be quick and effortless.
- **ER7 – Privacy:** Users should control what they share or remove.
- **ER8 – Persistence:** Echoes should remain visible to maintain location-based engagement.

## Design Implications

These requirements inform **mood tags, location-based Echoes, anonymous sharing, lightweight replies, privacy controls, and persistent music traces**.

## Validation

Prototype testing will evaluate whether contextual discovery feels relevant, human-curated Echoes create emotional connections, and anonymous interactions remain comfortable and intuitive.

**Full document:** [Experience Requirements](https://github.com/XiruWen/DECO3500_group_watermelon/blob/main/design/requirements.md)

## Early prototype (Yiqin Cai)
Four concepts and function diagram
| | |
|---|---|
| <img src="https://github.com/user-attachments/assets/6e36b518-3004-4db0-97fa-52cb4032823f" width="400"> | <img src="https://github.com/user-attachments/assets/c2c7b44d-4962-4406-abab-85c133190df4" width="400"> |
| <img src="https://github.com/user-attachments/assets/d02d2e10-c816-44b7-97a4-07c03bc50d24" width="400"> | <img src="https://github.com/user-attachments/assets/f10383fe-d3f7-4e23-bfdc-bbae1fc54a96" width="400"> |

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

<p align="center">
  <img src="https://github.com/user-attachments/assets/e27636f6-5723-4088-a2d8-f11c3d8a078b" width="700" alt="EchoSpot early prototype (v1)">
</p>

<p align="center"><em>Early prototype (v1): map of Brisbane with mood pins and the Nearby Echoes panel.</em></p>

**Early prototype (v1).** Our first working version turned Concept C into a mobile web app built on an interactive map of Brisbane.

1. **Map.** Echoes appear as pins, each with an icon showing its mood.
2. **Nearby Echoes.** A panel lists every echo inside an adjustable search radius. Each entry shows the title, the sharer's nickname, when it was left, its distance and its likes.
3. **Listening and leaving.** Users can play an echo straight from the list, or tap **+** to leave their own at their current position.
4. **Identity.** There is no login. Everyone starts with a nickname such as *Anonymous Traveler*.
5. **Testing aids.** A **Simulate location** toggle lets us try the experience without walking around, and demo echoes keep the map from looking empty.

We built this version to check whether people would understand finding and leaving music by place. It became the prototype we used in round 1 evaluation.

See the [Prototype changelog](https://github.com/XiruWen/DECO3500_group_watermelon/wiki/Prototype-changelog) for each change and the finding behind it.


## Evaluation findings (Chuxin Zhang)

**Method.** Six in-situ sessions with the v1 prototype, in the places it was designed for: three people left an echo (Brisbane Jazz Club, UQ Lakes, the Route 199 stop) and three others, tested separately, arrived later and looked for one. Participants thought aloud and were asked when they would *not* want this, rather than whether they liked it. Distance-gated playback and replying were not built yet, so the facilitator performed them.

**What we learned.** Being at the place is the value: all three finders refused to widen the 1 km radius — *"I could do that in any music app."* A title alone could not carry an echo; one finder expected a song, found nine seconds of humming, and opened nothing else. Sharers could not share the music they meant to — *"The song is in Spotify, not in my Files app"* — and raised copyright unprompted. Everyone wanted to answer in one gesture; nobody wanted direct contact. All six chose a nickname: what was missing was context, not identity.

**What changed.** Arrival-gated playback and no radius slider; track links instead of hosted audio; audio type and a required "why" note; one-tap replies with play counts.

**Limits.** Six participants, one session each, written up from field notes; no sharer and finder formed a pair. Full findings, evidence and the round 2 plan: [`evaluation/`](../tree/main/evaluation).

## Functional prototype (Lingjie Ruan)

We developed a functional prototype of **EchoSpot** to demonstrate the core location-based music sharing experience. Users can discover audio echoes around their current location through an interactive map and adjust the search radius to explore nearby content.


<p align="center">
  <img src="https://github.com/user-attachments/assets/187656f3-af07-4cef-9ade-eddc20ec5a58" width="700" alt="EchoSpot tradeshow stall">
</p>


*Figure 1. EchoSpot displays nearby audio echoes based on the user's location.*

Users can also leave their own echo at their current location by uploading an audio file or recording audio directly. Each echo can include a title and mood, allowing other users to discover and listen to it later.

<img width="704" height="634" alt="截屏2026-09-21 下午7 35 26" src="https://github.com/user-attachments/assets/71e353fb-fe5f-4e55-a1e8-ec35143ead8c" />

*Figure 2. Users can upload or record audio and leave an echo at their current location.*

A simulated location mode is included for testing the location-based interaction without physically travelling to different locations. The current prototype stores data locally in the browser and is mainly used to demonstrate and test the core interaction.

*This section describes v1, the version tested in round 1. The search-radius slider and remote playback were later replaced by a 50 m unlock; see [Iteration and final prototype](#iteration-and-final-prototype).*


## Iteration and final prototype

Round 1 produced five prioritised changes (see *What we are changing* above). Two further iterations followed; full detail is in the [Prototype changelog](https://github.com/XiruWen/DECO3500_group_watermelon/wiki/Prototype-changelog).

**Iteration 2: built from the round 1 evaluation**

- **Playback is gated by distance.** No finder in round 1 widened the search radius, which showed that being at the place is the value.
- **Streaming links** are offered as an alternative to audio files. A sharer could not leave a Spotify track in v1.
- **Each echo carries an audio-type label and a "why I left this here" note.** A finder who expected a song and found humming had stopped exploring.
- **Likes and one-tap replies** were added, with no direct messaging.
- **Play counts** are shown to the sharer, so leaving an echo never meets total silence.

**Iteration 3: making the concept legible on a phone**

- **Each echo shows its lock state before it is tapped.** A **Take me there** button opens directions.
- **Demo echoes are placed around the user,** and the map opens at street level.
- **A tab bar replaces the crowded single screen:** Map · Nearby · ＋ · You · More.
- **The You page closes the sharer's loop:** it shows the echoes a person left and how many times each was played.
- **Echoes left within 60 m of each other are listed together,** so a place builds a thread.

**Final version**

- **Audio is locked beyond 50 m.** From further away only the text description is shown, so arrival is the reward and a place cannot be browsed remotely.
- **Released music is shared as a streaming link.** Recording and uploading are for a person's own sounds.

**Tradeshow (Week 12)**

Visitors opened EchoSpot on their own phones by scanning a QR code or tapping an NFC tag. The browser asked them for location and microphone access, and they explored demo echoes seeded around the room. To show the sharer-to-finder loop, a phone was passed between two visitors: one left an echo, and the other found it. What we observed:

- **The core flow worked without help.** Following the stall guidance, visitors were able to both find and listen to an echo and leave one of their own, on their own phones.
- **The most common question was about content safety.** Many visitors asked what would stop someone from uploading offensive or harmful audio, and whether echoes are checked before others can hear them.
- **This confirmed moderation as a priority for deployment.** We explained that the prototype keeps echoes on each phone, so nothing reaches other people unchecked, and that a deployed version would review every echo before it is published (see [Ethical Considerations](https://github.com/XiruWen/DECO3500_group_watermelon/wiki/Ethical-Considerations)).

**Limitations**

- **Storage is local.** Echoes stay in the browser where they were made (IndexedDB), so multi-user interaction is demonstrated on a shared device.
- **Planned for deployment:** cloud storage, and review of each echo before it is published (see [Ethical Considerations](https://github.com/XiruWen/DECO3500_group_watermelon/wiki/Ethical-Considerations)).
- **Round 2 evaluation has not been run.** It is planned as paired sessions on two devices ([test plan](https://github.com/XiruWen/DECO3500_group_watermelon/blob/main/evaluation/test-plan.md)).

## Who did what

| Member | Main contributions |
|---|---|
| Yiqin Cai (Rach) | Concept sketches A–D, early and functional prototype, stand-up records |
| Lingjie Ruan (Jay) | Functional prototype (v1–v3), deployment |
| Xiru Wen (Lily) | User research synthesis, social & mobile computing mapping, repository and README |
| Jie Wen (Cho) | Experience requirements (ER1–ER9) |
| Chuxin Zhang (Cristina) | Round 1 evaluation; mobile interface rebuild (tab bar, lock states, echoes that share a spot, You page) and responsive layout; demo content and playback fixes; Ethical Considerations; prototype changelog; tradeshow walkthrough |
| All members | Interviews (15 in total), poster, pitch, tradeshow |

## References

Bassoli, A., Moore, J., & Agamanolis, S. (2006). tunA: Socialising music sharing on the move. In K. O'Hara & B. Brown (Eds.), *Consuming music together: Social and collaborative aspects of music consumption technologies* (pp. 151–172). Springer.

Frith, J., & Saker, M. (2017). Understanding Yik Yak: Location-based sociability and the communication of place. *First Monday, 22*(10). https://doi.org/10.5210/fm.v22i10.7442

Launay, J., & Dunbar, R. I. M. (2015). Playing with strangers: Which shared traits attract us most to new people? *PLOS ONE, 10*(6), e0129688. https://doi.org/10.1371/journal.pone.0129688

