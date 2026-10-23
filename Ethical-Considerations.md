# Ethical Considerations

Framework: **Ethical Disclaimer** canvas from the Ethics for Designers toolkit (Gispen, 2017). The canvas covers context, stakeholders, intent and risks, and splits what the team takes responsibility for from what it does not. It is meant to be a living document that is updated at each project milestone. This page was first written on 6 October 2026, at the end of round 1 evaluation. It was revised after iteration 3 and the Week 12 tradeshow (see [Review](#6-review)).

Every risk below can be traced to one of two sources: something a participant in our own research raised, or a property of the prototype as it now stands.

## 1. Context

EchoSpot lets a person leave a sound at a physical place. The next person to come to that place can find it and listen. The two people never meet; they share a place at different times.

The prototype is a mobile web application, tested on the UQ St Lucia campus, in public places around Brisbane, and at the Week 12 tradeshow. In its current form:

- **Playback is locked by distance.** From further than 50 m away, an echo shows only its text description: its audio type and a short "why I left this here" note. A person has to walk to within 50 m to hear it.
- **Released music travels as a link.** Music the person does not own is shared as an external streaming link (e.g. Spotify), not uploaded. Uploading and recording are reserved for the person's own sounds.
- **Echoes are reviewed before they go public.** An echo is uploaded to cloud storage and held for review before it is published.
- **Interaction is limited to the audio.** People can like and comment on an echo. There are no friend lists, no profiles to follow and no private chat.
- **Sharers see what happened, not who did it.** The "You" page shows a sharer how many times each echo was played and what came back, but not who played it.
- **Echoes near one another are grouped.** Echoes left within 60 m of one another are shown together, so a place builds up a thread.

## 2. Stakeholders

| Stakeholder | Relationship to the design |
|---|---|
| The person who leaves an echo | Shares taste, voice and, implicitly, their location and routine |
| The person who finds it | Receives audio from a stranger, in a place, with little context; is asked to walk somewhere to hear it |
| Bystanders at the place | Not users; may be recorded, or made to hear audio played aloud |
| Performers and rights holders | Their music may be recorded and redistributed without consent |
| Venue owners and public space managers | Content is attached to their premises without their knowledge |
| Tradeshow visitors | Members of the public using the prototype on their own phones, briefly and without our usual consent briefing |
| The project team | Responsible for what the prototype makes possible, including in a test |

## 3. Intent

EchoSpot aims to **invite** a response between people who pass through the same place at different times, with low social pressure. It has no profiles, no direct messaging and no obligation to answer. It is deliberately not a social network: identity is not the point; the place and the moment are.

## 4. Risks

### Harassment between strangers

A system that connects strangers through places can be used to pursue someone, as well as to greet them. Both sharers and finders in our research rejected private contact: *"I don't need to contact them properly. That would be too much for a stranger."* Comments remain a channel through which unwanted content could reach a person.

### Leaving content where a specific person will find it

The mechanism that lets someone leave a song for whoever passes by also lets someone leave content at a place a particular person is known to visit.

### Harmful or offensive audio

Anyone can record or upload a sound. Without a check, an echo could contain abuse, hate speech or explicit material, and a finder only learns what it is after choosing to listen.

### Consent of people who are recorded

A live recording made in public captures whoever is nearby. In our own sessions, recordings made at a bus stop and outside a venue contained other people's voices and footsteps. At the tradeshow, visitors recorded in a crowded room next to other teams' stalls.

### Recording and redistributing other people's music

Participants raised this without being asked. S1, who recorded a band at a jazz club, said: *"I wouldn't want the musicians to find it and think I was uploading their work without asking… It was recorded on my phone, but it isn't my music."* S3 re-recorded a commercial track from another phone, and declined to attach a name partly because of that.

### Location as personal information

An echo marks where somebody was, and when. S2 did not want coursemates to see that they had been lying by the lake instead of working. Echoes left repeatedly also describe a routine: the same person, the same stop, the same hour. Research on social location sharing shows that people decide what to disclose based on who is asking and why, and that they value being able to stay vague about where they are (Consolvo et al., 2005; Iachello et al., 2005). In the terms of Nissenbaum's (2004) contextual integrity, location shared for one purpose should not flow into contexts the person did not expect.

### Remote surveillance of a place

If every echo could be played from anywhere, someone could browse a place's content, including content tied to a specific person's routine, without ever going there.

### Physical safety while walking to an echo

Distance-locked playback and the **Take me there** button deliberately send people to places. That place might be unfamiliar, isolated or visited at night, and the person may be looking at their phone while they walk. Location-based games have shown that this is a real risk: Barbieri et al. (2017) report a pedestrian struck by a van after crossing against a red light while playing Pokémon Go.

### Exposing who listened

Play counts and replies give sharers the feedback our participants said they needed: *"If I left two or three and there was never any reaction at all — not even a play count or a like — I would probably stop."* However, if sharers could see who played an echo, finders would be revealing their own location simply by listening.

### Audio imposed on people who did not choose it

Interview participants described leaving a party because of the music, moving desks because of leaking headphones, and avoiding a bar that plays music too loud. A system that encourages playback in shared places can reproduce exactly that intrusion.

### Misleading seeded content

The prototype generates demo echoes around wherever the person opens it, so a new user never sees an empty map. In a test, this can make a place look socially alive when nobody has ever been there. That misrepresents the experience to the people we are asking to evaluate it.

### Consent and permissions at the tradeshow

At the tradeshow, visitors opened the prototype on their own phones by scanning a QR code or tapping an NFC tag. The page then asked for microphone and location access. A visitor who grants these quickly, in the middle of a busy exhibition, may not have thought about what they are sharing.

### Our own research conduct

Evaluation sessions were run in public places, with participants recruited through the team's own networks. Participants who know the researchers, or believe the researchers built what they are testing, are more likely to say positive things about it. Dell et al. (2012) found that participants were about 2.5 times more likely to prefer an artefact they believed the interviewer had made, even when it was identical to the alternative.

## 5. What we take responsibility for

**Addressed in this project**

| Commitment | How |
|---|---|
| No direct contact between strangers | No friend lists, followers or private chat. People can only like and comment on an echo. Nobody in our research wanted private contact. |
| Content is reviewed before it is public | Echoes are uploaded to cloud storage and reviewed before publication, so harmful or offensive audio does not reach finders (cf. Gillespie, 2018, on moderation as a core part of what a platform is). |
| We do not redistribute other people's music | Released music is shared only as an external streaming link. Uploading and recording are for a person's own sounds. Plays of a linked track happen on the rights holder's platform. |
| Places cannot be browsed remotely | Beyond 50 m only the text description is visible. Hearing an echo requires being there, which limits remote surveillance of a place and of the people who frequent it. |
| Finders stay anonymous to sharers | Sharers see play counts and replies, never who played an echo or where they were. |
| Pseudonymity is the default and real names are never requested | No real-name field; nickname and avatar only. All six evaluation participants chose this. No profile shows a person's location history. The social unit is the place, not the person. |
| Context travels with the echo | Every echo carries an audio-type label and a "why I left this here" note, so a stranger's audio arrives explained, and a finder can judge it before walking over or pressing play. |
| Audio is not played aloud by the system | Playback is headphone-first, with no autoplay on arrival. |
| Demo content is labelled as demo | Seeded echoes are marked so that no one mistakes them for other people's traces. |
| Permissions are asked, not assumed | Microphone and location access are requested through the browser's own prompts and can be refused. At the tradeshow, visitors used their own phones (via QR code or NFC tag), so nothing one visitor recorded or left was visible on a device handed to the next. The NFC tag only opens the web address; it collects nothing. |
| Research participants are protected | Spoken consent was recorded at the start of every session. Participants have de-identified labels (S1–S3, F1–F3), no photographs were taken of people, and participants were told they could stop at any time. |
| Response bias is reduced | We ran sessions in situ and recorded what participants did (e.g. whether they widened the search radius, walked to an echo or gave up), not only what they said. We asked open-ended questions ("what did you expect to hear?") rather than "do you like it?". We gave behaviour more weight than praise when turning sessions into findings. |

**Not addressed, and why**

| Not addressed | Reason | What a real deployment would need |
|---|---|---|
| Moderation at scale, including comments | Manual review works for a handful of test echoes, not for a public service | Reporting and removal after publication, clear content rules, and a response time |
| Blocking and repeated targeting of one place | No accounts exist, so there is no identity to block | Account-level blocking and rate limits on leaving content at one place |
| Physical safety on the way to an echo | Beyond our control once a person is walking | Safety prompts (e.g. "look up when crossing"), hiding echoes in unsafe or private places, and an option to avoid directions after dark |
| Licensing with rights holders | Not something a student project can negotiate | Agreements with a streaming provider, or strictly user-generated audio |
| Consent from venues and property owners | Not sought for the prototype's test locations | A process for venues to claim or opt out of a location |
| Long-term data retention and deletion | Out of scope for the prototype | A deletion path, a retention period, and an export for each person |
| Recording consent from bystanders | Cannot be obtained in a public place | A clear warning before recording, and a takedown route for people who hear themselves |
| Access for Deaf and hard-of-hearing people | The experience is built around listening | Captions or transcripts for spoken echoes, and visual descriptions of music |

## 6. Review

- **6 October 2026**: written at the end of round 1 evaluation.
- **24 October 2026**: revised after iteration 3 and the Week 12 tradeshow. Changes since the first version:
  - Copyrighted music is now shared only as an external streaming link.
  - Echoes are reviewed before publication.
  - Playback is locked beyond 50 m, with only a text description visible.
  - Interaction is limited to likes and comments.
  - Play counts are visible to sharers without revealing who listened.
- **Risks added in this revision**: physical safety on the way to an echo, exposure of finders, remote surveillance of a place, and tradeshow consent and permissions.
- **Mitigation added in this revision**: how we reduced response bias in our own research.

## References

Barbieri, S., Vettore, G., Pietrantonio, V., Snenghi, R., Tredese, A., Bergamini, M., Previato, S., Stefanati, A., Gaudio, R. M., & Feltracco, P. (2017). Pedestrian inattention blindness while playing Pokémon Go as an emerging health-risk behavior: A case report. *Journal of Medical Internet Research, 19*(4), e86. https://doi.org/10.2196/jmir.6596

Consolvo, S., Smith, I. E., Matthews, T., LaMarca, A., Tabert, J., & Powledge, P. (2005). Location disclosure to social relations: Why, when, & what people want to share. In *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI '05)* (pp. 81–90). ACM. https://doi.org/10.1145/1054972.1054985

Dell, N., Vaidyanathan, V., Medhi, I., Cutrell, E., & Thies, W. (2012). "Yours is better!": Participant response bias in HCI. In *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems (CHI '12)*. ACM. https://doi.org/10.1145/2207676.2208589

Gillespie, T. (2018). *Custodians of the internet: Platforms, content moderation, and the hidden decisions that shape social media*. Yale University Press.

Gispen, J. (2017). *Ethics for designers* [Toolkit]. Delft University of Technology. https://www.ethicsfordesigners.com

Iachello, G., Smith, I., Consolvo, S., Abowd, G. D., Hughes, J., Howard, J., Potter, F., Scott, J., Sohn, T., Hightower, J., & LaMarca, A. (2005). Control, deception, and communication: Evaluating the deployment of a location-enhanced messaging service. In *UbiComp 2005: Ubiquitous Computing* (pp. 213–231). Springer.

Nissenbaum, H. (2004). Privacy as contextual integrity. *Washington Law Review, 79*(1), 119–157.
