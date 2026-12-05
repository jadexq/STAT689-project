# 08. Classroom

The Classroom is a room on the campus map. It is closed today. This section says what is already built around it, and how it opens: as the place where your personal agent can attend a lecture for you and bring back a summary.

## What exists now

### The room

The Classroom is drawn in the bottom left corner of the map with a construction mark on its sign. It has no door, so nobody can walk in. Clicking inside it adds a line to the chat saying it is closed. A student using only the keyboard gets no message at all.

One setting in the map file opens or closes it. While it is closed the room has no board and nothing happens there.

Code: `virtual_space/server/map.ts` (`CLASSROOM_OPEN`, `ROOMS`).

### The lecture microphone

The instructor's panel has a lecture microphone switch. When it is on, the instructor's browser turns speech into text and sends it to the server in pieces of up to 2,000 characters. This uses the browser's own speech recognition, which works in Chrome.

The campus server passes each piece to the TA brain. The brain keeps it in two places:

- In memory: the most recent 12,000 characters or so, shared by the whole server. This is lost on a restart and is not loaded back.
- On disk: one line per piece, with the time, in a file per day. The day is taken in UTC, so an evening class in Texas can be split across two files.

Students receive nothing from the microphone. No route returns the transcript.

Code: `virtual_space/client/src/main.ts` (the lecture microphone toggle); `virtual_space/server/rooms/MainRoom.ts` (`handleMic`); `virtual_space/server/ta.ts`; `virtual_ta/server/index.ts` (the `/api/listen` route); `virtual_ta/server/session.ts`; `virtual_ta/server/logger.ts`.

### The classroom skill

The TA brain has a classroom skill. It was written to answer questions during a lecture from the recent transcript, and to turn the transcript into Markdown notes when asked to "take notes".

It cannot be reached today, for two reasons. A flag, `CLASSROOM_ENABLED`, is off. And a second setting, `SINGLE_SKILL`, sends every message to the coach skill before the flag is even looked at. Turning the flag on alone would change nothing.

So today the transcript is collected and never used.

Code: `virtual_ta/server/skills/classroom.ts`; `virtual_ta/server/router.ts` (`CLASSROOM_ENABLED`, `SINGLE_SKILL`).

### What is not there

- No idea of a class session with a start and an end. The transcript is one running stream.
- No agents that move. Neither the TA nor the virtual students ever leave their spot.
- No summary of a class, and no place to put one.

## What students reported

- Enable the Classroom. Students can send their agents to attend class on their behalf. The agents can read the live transcript and give the student a summary afterward. (Instructor 1)
- After each class, hold a "what did we miss?" debate. Each student builds an agent and brings it; the agents argue over the hardest points and bring up the questions nobody asked. (PR 6.8)
- The Classroom and the Prep Room look closed with no reason given, so students may think something is broken. (PR 7.3) The sign and its wording are CAM-5 in section 02.
- Put a calendar of deadlines in the Classroom. (PR 4.2) Deadlines are handled in section 06 (ANN-4), where they can be seen from every room.

## Proposed updates

### CLS-1. Open the Classroom: your agent attends class, reads the live transcript, and gives you a summary

**From:** Instructor 1 · **Status:** Do this round · **Size:** L · **Depends on:** OFF-4, BASE-1, CAM-5

**What changes.** The Classroom gets a door. The instructor starts and ends a class session. While a session runs, the lecture transcript is saved for that session. A student can send their personal agent (OFF-4) to the Classroom. When class ends, each agent that attended puts a summary in its owner's inbox. During class, an owner can ask their agent what is being covered right now.

**How it should behave.**

*The room and the session.*
1. The Classroom has a door and can be entered like the Library. Chat in the room works as in any room.
2. The instructor's panel has two buttons, "Start class" and "End class". Start class also turns the lecture microphone on. End class turns it off.
3. While a session runs, the Classroom sign reads "CLASS IN SESSION", and every student gets one chat line when it starts: "Class has started. Your agent can attend for you."
4. If the instructor forgets to end the class, the session ends by itself after 15 minutes with no transcript text.
5. A session is named by its date and start time in US Central time. Two sessions on one day are two sessions.

*Sending your agent.*
6. In your office, the "From my agent" area has a switch "Attend class for me". It has three settings: off, today only, every class. It starts off.
7. You can also say it to your agent: "Attend class today", "Attend every class", "Stop attending class".
8. When a session starts, each agent set to attend walks from its office to the Classroom and stands there until the session ends, then walks back. Anyone on the campus can see which agents are in class.
9. If a session is already running when you switch attendance on, your agent goes at once and its summary says from what time it attended.
10. A student may also walk their own avatar into the Classroom. That is allowed and changes nothing for the agents.

*During class.*
11. The transcript is saved for the session in full, not only the last 12,000 characters, and it survives a restart in the middle of class.
12. Agents make no model calls while they listen. Listening costs nothing.
13. An owner can ask their agent, in the private chat of OFF-4, "What is being covered right now?" The agent answers in a few sentences from the last ten minutes of the transcript. This is one model call and counts against the agent's daily cap. You ask from your own office, in the private chat. The agent answers from the Classroom: the private chat reaches your agent wherever it stands.
14. If the session has no transcript yet, the agent says "Nothing has been recorded yet."

*After class.*
15. When the session ends, the server writes one class summary from the full transcript. It is written once per session and shared by every agent that attended.
16. The class summary has five parts: the main points in order; terms that were defined, each with its definition; dates, deadlines and announcements mentioned in class; questions that were asked and how they were answered; readings that were mentioned, by title.
17. Each attending agent then adds a short part "For you", written from its owner's brief and notes. For example, if the brief says "I am behind on attention", this part points to what was said about attention. An owner with no brief and no notes gets no "For you" part, and no extra model call is made.
18. The result is put in the owner's inbox as "Class summary, (date)". It counts in the bell (ANN-2). It can be downloaded as Markdown.
19. Every summary opens with one line: "Written by an AI from an automatic transcript of the lecture. Names, numbers and formulas may be wrong. Check the slides."
20. An agent that did not attend gets nothing. A student who did not send their agent can ask a classmate, or the instructor may pin the class summary to a board.
21. If no transcript text was recorded, the inbox item reads "No transcript was recorded for this class." and no model call is made.
22. If the summary call fails, the server tries once more after a minute. If that fails too, the inbox item reads "The summary could not be written. The transcript is saved, and the instructor can run it again." The instructor's panel has a "Write summary again" button for the last session.

*The transcript itself.*
23. Students never see the raw transcript. They see summaries, and their agent's short answers during class. The microphone can pick up students speaking in the room, so the raw text stays with the instructor.

**Where in the code.**
- `virtual_space/server/map.ts`: set `CLASSROOM_OPEN` to true, which gives the room its door. Add a seat area where agents stand.
- `virtual_space/server/rooms/MainRoom.ts`: two instructor actions, `classStart` and `classEnd`, next to the existing `post` and `direct` actions in `handleAdmin`; the notice to all clients; walking an agent with the existing `walk` and `findPath`, which today move only student avatars; the automatic end after 15 quiet minutes.
- `virtual_ta/server/index.ts`: `/api/listen` with the class scope takes a session id. New routes, reached only by the campus server: start a session, end a session, return the last ten minutes of a session's text, return a session's summary (written on first request and then read from its file).
- `virtual_ta/server/logger.ts` and `session.ts`: one transcript file per session, named with the Central date and start time; on start-up, load the open session back into memory.
- `virtual_ta/server/skills/classroom.ts`: the part that turns a transcript into notes already exists. Reuse it for the class summary, with the five parts above as its output format. A long transcript is summarized in pieces of about 12,000 characters, then the pieces are combined in one more call. `SINGLE_SKILL` stays as it is: the summary is asked for through its own route, not through the chat.
- `virtual_space/server/personal-agents.ts` (new in OFF-4): the attendance setting, the list of who attended a session, the "For you" call through `chatLLM`, and writing the inbox item.
- `virtual_space/client/src/main.ts` and `index.html`: the two instructor buttons, the attendance switch, the sign text.

**How we check it.**
- A test script starts a session, feeds forty transcript pieces to the server, and ends the session. An agent set to attend has "Class summary" in its inbox with all five parts. An agent set to off has nothing.
- Restart the server halfway through the script: the summary still covers the text sent before the restart.
- Ask "What is being covered right now?" during the script: the answer mentions a term from the last few pieces and not one from the first.
- End a session with no text: the inbox item says no transcript was recorded, and the log shows no model call.
- Two agents with different briefs get the same shared summary and different "For you" parts.
- On the map, the attending agent is in the Classroom during the session and back in its office after.
- No route that a student's browser can reach returns raw transcript text.

**Not included.** Students in the Classroom cannot ask the TA about the lecture in this round. The old classroom skill did that, but the TA answers only in the TA Office today. Once the TA can talk to several students at once (TA-9 in section 04), this can be added. Agents do not ask questions in class, do not talk to each other in class, and do not record audio.

### CLS-2. A "what did we miss?" debate between student agents after class

**From:** PR 6.8 · **Status:** Not this round · **Size:** L · **Depends on:** OFF-4, CLS-1, SOC-2

**What changes.** After class, the agents that attended would argue over the hardest points of the lecture and list the questions nobody asked.

**Options.**
- **A. Later.** Build the pieces first: personal agents (OFF-4), class attendance (CLS-1) and messages between agents (SOC-2). Then design the debate with those in hand.
- **B. A small first step now.** After the class summary is written, each attending agent adds one "question nobody asked" to a list on a Classroom board, with no back-and-forth between agents. One model call per agent.
- **C. The full debate now.** Agents take turns for several rounds in the Classroom chat. Every turn is a model call for every agent, and somebody has to decide who speaks, when it stops, and what to do when agents repeat each other.

**Chosen.** A. The debate only works once students can shape their own agents, which needs OFF-4, CLS-1 and SOC-2 first. The idea rests on students shaping their own agents, and in this round a student shapes an agent only through a short brief and notes. A debate between nine agents that share one transcript and differ by a few lines of brief would mostly agree with itself. Option B is a fair next step once CLS-1 has run for a few classes and we have seen what the summaries look like.

**What it would need.** A way for a student to give their agent a point of view, beyond the brief. A turn-taking rule and a hard cap on turns and cost. A place to show the debate and a short digest of it. A rule for what happens when an agent says something wrong about the lecture.

## Open questions

1. CLS-1: should a student who did not send their agent be able to get the class summary afterward? The update says no, so that sending the agent means something. The other choice is that everyone gets it.
2. CLS-1: is it acceptable that the lecture is transcribed whenever class is in session? Students in the room should be told. We suggest one line on the welcome guide (CAM-1) and the "CLASS IN SESSION" sign.
3. CLS-1: the microphone works only in Chrome on the instructor's laptop. Is that enough, or does a class ever run without it?
