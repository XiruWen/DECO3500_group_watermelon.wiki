# Ethical Considerations

Framework: **Ethical Disclaimer** canvas, Ethics for Designers (ethicsfordesigners.com) —
context, stakeholders, intent, risks, and a division of what the team takes responsibility for.
The canvas is meant to be a living document; this page was written at the prototype stage and is
revisited at each milestone.

Every risk below is traceable either to something a participant in our own research raised, or to
a property of the prototype as it currently stands.

## 1. Context

EchoSpot lets a person leave a sound at a physical place. The next person to come to that place
can find it and listen. The people involved never meet: they share a place at different times.

The prototype is a mobile web application tested on the UQ St Lucia campus and in public places
around Brisbane. It has no accounts, stores data in the browser only, and accepts any audio file.

## 2. Stakeholders

| Stakeholder | Relationship to the design |
|---|---|
| The person who leaves an echo | Shares taste, voice and, implicitly, their location and routine |
| The person who finds it | Receives audio from a stranger, in a place, with little context |
| Bystanders at the place | Not users; may be recorded, or made to hear audio played aloud |
| Performers and rights holders | Their music may be recorded and redistributed without consent |
| Venue owners and public space managers | Content is attached to their premises without their knowledge |
| The project team | Responsible for what the prototype makes possible, including in a test |

## 3. Intent

EchoSpot aims to **invite** a response between people who pass through the same place at
different times, with low social pressure: no profiles, no direct messaging, no obligation to
answer. It is deliberately not a social network, and identity is not the point — the place and the
moment are.

## 4. Risks

### Consent of people who are recorded

A live recording made in public captures whoever is nearby. In our own sessions, recordings made
at a bus stop and outside a venue contained other people's voices and footsteps.

### Recording and redistributing other people's music

Raised by participants without being asked. S1, who recorded a band at a jazz club, said: *"I
wouldn't want the musicians to find it and think I was uploading their work without asking… It
was recorded on my phone, but it isn't my music."* S3 re-recorded a commercial track from another
phone and declined to attach a name partly because of that. The prototype currently accepts any
audio file, which is the configuration both participants were uneasy about.

### Location as personal information

An echo marks where somebody was, and when. S2 did not want coursemates to see that they had been
lying by the lake instead of working. Echoes left repeatedly also describe a routine: the same
person, the same stop, the same hour.

### Audio imposed on people who did not choose it

Interview participants described leaving a party because of the music, moving desks because of
leaking headphones, and avoiding a bar that plays music too loud. A system that encourages
playback in shared places can reproduce exactly that intrusion.

### Leaving content where a specific person will find it

The same mechanism that lets someone leave a song for whoever passes by lets someone leave
content at a place a particular person is known to visit. There is no reporting, blocking or
moderation in the prototype.

### Misleading seeded content

The prototype ships with locally generated demo echoes so that a new user sees an active map. In a
test this can make a place look socially alive when nobody has ever been there, which misrepresents
the experience to the people we are asking to evaluate it.

### No account, no control

Because data is stored in the browser with no account, a person cannot delete an echo from
another device, withdraw something they left, or report what someone else left.

### Our own research conduct

Evaluation sessions were run in public places with participants recruited through the team's own
networks, which carries a risk of participants feeling obliged to be positive.

## 5. What we take responsibility for

**Addressed in this project**

| Commitment | How |
|---|---|
| Pseudonymity is the default and real names are never requested | No real-name field; nickname and avatar only. All six evaluation participants chose this |
| No direct messaging between strangers | Responding is limited to leaving a track in reply; nobody in our research wanted private contact |
| We do not host copyrighted audio | An echo references a track (link or identifier); recording is reserved for a person's own sounds |
| Audio is not played aloud by the system | Playback is headphone-first; no autoplay on arrival |
| Demo content is labelled as demo | Seeded echoes are marked so that no one mistakes them for other people's traces |
| Research participants are protected | Spoken consent recorded at the start of every session, de-identified labels (S1–S3, F1–F3), no photographs of people, and participants told they could stop at any time |
| Context travels with the echo | A short "why I left this here" note, so a stranger's audio arrives explained rather than anonymous and bare |

**Not addressed, and why**

| Not addressed | Reason | What a real deployment would need |
|---|---|---|
| Content moderation at scale | Out of scope for a course prototype with a handful of seeded users | Reporting, review and removal, with a response time |
| Blocking and harassment prevention | No accounts exist, so there is no identity to block | Account-level blocking and rate limits on leaving content at one place |
| Licensing with rights holders | Not something a student project can negotiate | Agreements with a streaming provider, or strictly user-generated audio |
| Consent from venues and property owners | Not sought for the prototype's test locations | A process for venues to claim or opt out of a location |
| Long-term data retention and deletion | Local storage only | A deletion path, a retention period, and an export for each person |
| Recording consent from bystanders | Cannot be obtained in a public place | Automatic detection or a clear warning before recording, and a takedown route |

## 6. Review

Written 6 October 2026, at the end of round 1 evaluation. To be revisited before the Week 12
tradeshow, where members of the public will use the prototype, and again before final submission.
