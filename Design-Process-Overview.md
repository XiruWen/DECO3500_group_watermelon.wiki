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
We ran 15 interviews with students, a music club member, three creators, and one music app planner. Four things came up every single time.

One, people choose music by the moment, by their mood, the weather, what they're doing, not by a fixed taste. Two, a song sticks to a place once something happens there, a bus stop, a park, even a lift. Three, a trace is only trusted if there's a person and a reason behind it. Without that it's just an algorithm, and anonymity actually makes people more curious. Four, people want to reply to a trace but often don't, because replying is effort or awkward, and that reply is the moment that matters.
## Interview Keywords

| Theme | Keyword | Meaning / evidence | Design implication|
|---|---|---|---|
| Contextual computing | Moment-driven | People pick by mood, weather, what they're doing, not a fixed taste | Each echo carries a mood and scene tag |
| Contextual computing | Ambient sound memory | Grinder, lift, mahjong sounds are the strongest place anchors | Let users record their own ambient sound, keep traces |
| Time-space matrix | Place-binding | A song sticks to a place once something happens there (lift, bus 66, park, lake) | Song pinned to a real spot on the map |
| Curation over algorithm | Human curation | A messy playlist proves a human chose it, and people love that | EchoVibe shared queue that shows who picked it |
| Curation over algorithm | Discovery through people | Friends, communities, small venues; info is scattered | Place based distribution instead of algorithm feed |
| Curation over algorithm | Creator discovery gap | Indie makers most worry about being found by the right people | Let creators drop tracks at meaningful places |
| Social, not social media | Person plus reason | A song with no name and no why is just an algorithm | Add a why line, anonymous but with context |
| Social, not social media | Anonymous curiosity | A stranger's trace has zero social pressure, so people listen harder | Nickname and avatar only, no live location |
| Awareness to conversation | Want to reply but don't | They hold back because it's effort or awkward | One-step reply, like as icebreaker |
| Privacy and self-presentation | Leaving is performing taste | Dropping a song shows your taste and risks privacy (anyone can guess where I am) | Leaving stays deliberate, allow edit and remove |
| Privacy and self-presentation | Asymmetric use | Everyone takes more than they give, and picks anonymous spots | Accept the imbalance, let people pick by anonymity |
| Cold start | Persistence is trust | If a trace vanishes, the app feels dead | Seed local echoes, keep density within campus |

## Key findings

| # | Finding | Design implication |
|---|---|---|
| F1 | Choice is made by the moment, not a fixed taste | Each echo carries a mood and scene tag |
| F2 | A song binds to a place once something happens there (students, creators, planner all say so) | Song pinned to a spot (EchoNotes) |
| F3 | A trace is trusted only with a person and a reason; anonymity raises curiosity and safety | Nickname and avatar only, no live location, add a why line |
| F4 | People want to reply but often don't; the reply is the moment that matters | One-step reply, like as icebreaker, reject listen only |
| F5 | Leaving is performing taste, with privacy risk, and use is naturally asymmetric | Leaving stays deliberate, allow edit and remove, accept the imbalance |
| F6 | Creators' biggest pain is being found by the right people; everyone wants discovery with a story | Place based distribution, with context, with own recording |

## Social & Mobile Computing mapping

| Course concept | What the research shows | How EchoSpot answers |
|---|---|---|
| **Time-space**: same vs different time, same vs different place, makes four cases. A phone app is most useful for "different time, same place" (you see what someone left after they're gone) | Parties are same time same place; but lift songs and bus 66 songs are found "different time, same place" | EchoSpot's main mode sits in that "different time, same place" cell, where tech actually earns its keep |
| **Awareness to conversation to mutual learning**: first you notice a trace, then you reply, then over time the trace builds into shared memory | Many traces get seen but not answered, the conversation step breaks | We add the reply step on purpose, so an echo can go from noticed to answered |
| **Contextual computing**: the app should know the "here and now" background, not just a GPS pin | Mood, weather, what you're doing | We treat context as atmosphere plus the moment, not coordinates; so an echo carries a mood tag and a why line |
| **Social, not social media**: real human interaction, not another platform to grow followers and a persona | People want anonymity, they don't want to be friends with the barista | No profile, no follows, no feed; the social unit is a place, not a person |

## Clear experience requirements (Jie Wen)


## Early prototype (Yiqin Cai)
Four concepts and function diagram
| | |
|---|---|
| <img src="https://github.com/user-attachments/assets/6e36b518-3004-4db0-97fa-52cb4032823f" width="400"> | <img src="https://github.com/user-attachments/assets/c2c7b44d-4962-4406-abab-85c133190df4" width="400"> |
| <img src="https://github.com/user-attachments/assets/d02d2e10-c816-44b7-97a4-07c03bc50d24" width="400"> | <img src="https://github.com/user-attachments/assets/f10383fe-d3f7-4e23-bfdc-bbae1fc54a96" width="400"> |

Early prototype

<img src="https://github.com/user-attachments/assets/e27636f6-5723-4088-a2d8-f11c3d8a078b" width="800">


## Evaluation findings (Chuxin Zhang)


## Functional prototype (Lingjie Ruan)

We developed a functional prototype of **EchoSpot** to demonstrate the core location-based music sharing experience. Users can discover audio echoes around their current location through an interactive map and adjust the search radius to explore nearby content.

<img width="1467" height="710" alt="截屏2026-09-21 下午7 31 58" src="https://github.com/user-attachments/assets/8e4abbe4-bdbb-4c52-af41-0aa530d6c7ae" />

*Figure 1. EchoSpot displays nearby audio echoes based on the user's location.*

Users can also leave their own echo at their current location by uploading an audio file or recording audio directly. Each echo can include a title and mood, allowing other users to discover and listen to it later.

<img width="704" height="634" alt="截屏2026-09-21 下午7 35 26" src="https://github.com/user-attachments/assets/71e353fb-fe5f-4e55-a1e8-ec35143ead8c" />

*Figure 2. Users can upload or record audio and leave an echo at their current location.*

A simulated location mode is included for testing the location-based interaction without physically travelling to different locations. The current prototype stores data locally in the browser and is mainly used to demonstrate and test the core interaction.
