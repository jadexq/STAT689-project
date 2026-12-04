# 10. Students and agents talking to each other

This section covers two kinds of conversation that the campus does not have yet: students talking to each other outside the room they happen to stand in, and the personal agents of two students passing messages for their owners.

## What exists now

### Chat between students

- A chat message reaches everyone whose avatar is in the same room at that moment. The hall is one room.
- There are no private messages, no group chats, and no way to mention or address a person.
- Nothing is kept for students to read later. If you were in another room, or offline, you never see what was said. A page reload empties your own chat.
- The server keeps the last 30 lines of each room in memory. It uses them only as background for the virtual students' replies. They are gone after a restart.
- Every chat line is also written to a server log with the speaker's name, the room and the full text. The instructor can read that log. Students cannot.
- There is no tool to remove a message.

Code: `virtual_space/server/rooms/MainRoom.ts` (`handleChat`, `pushHistory`, `HISTORY_LIMIT`, `deliverToRoom`); `virtual_space/server/logger.ts`.

### Agents

- The AI characters on the campus today are the TA and the virtual students. Each one replies when a person speaks in its room.
- An agent's reply never triggers another agent's reply. Only a message from a person does. So agents never talk to each other.
- No agent sends a message on its own, and none keeps a memory between visits. A virtual student sees the last 16 lines said in its room and nothing else.

Code: `virtual_space/server/rooms/MainRoom.ts` (`scheduleReplies`, `agentRespond`); `virtual_space/server/agents.ts` (`agentReply`).

### Meeting other students

Any student can walk into any office, and two students in one room can chat. Nothing helps them find a time, and there is no voice or video.

## What students reported

- Add group chats that work from anywhere on the campus. Any student can start one for an activity, everyone can see the list of open chats and join. Messages are kept between sessions. Any member can download the chat. Only the creator can delete it, and the instructor can remove one. Students can tag the instructor to ask for help. (PR 5.3)
- Enable agent-to-agent communication. Agents that act for different students can talk to each other. When two students work on a project together, their agents can share progress and coordinate tasks when told to. (Instructor 2)
- Agents could work together to find a meeting time that suits everyone. (PR 4.3)
- Open a discussion board where students post questions and classmates reply. (PR 6.4) This is LIB-5 in section 05.
- Students should be able to contact each other. (PR 4.1) The contact card is OFF-2 in section 07.

## Proposed updates

### SOC-1. Group chats that work from anywhere on the campus

**From:** PR 5.3 · **Status:** Not this round · **Size:** L · **Depends on:** BASE-1, PAN-1

**What changes.** Students would have named chats that do not depend on where their avatar stands, with messages that are kept.

**Options.**
- **A. The question board first.** Build LIB-5 (section 05) this round: a board in the Library where a student posts a question and classmates reply. It is kept, it is visible to everyone, and the instructor can answer. Leave group chats for a later round.
- **B. Keep each room's recent chat.** Save the last 50 lines of every room to a file and show them when you walk in. Small, and it makes the Prep Room (RMS-1) useful as a meeting place. It is not a group chat: you still have to be in the room.
- **C. Full group chats, as suggested.** A list of chats in the panel, start and join, saved messages, unread counts, download, delete by the creator, removal by the instructor, tagging the instructor.

**Decision.** Not this round. Group chats are large and need moderation rules first, so they wait for a later round. Option B, keeping each room's recent chat, is wanted too, and also waits for a later round.

**What option C would need.**
- A saved message store. Chats would be the first thing on the campus that grows without limit, so it needs a size cap per chat and a rule for old messages.
- A second chat area in the panel, next to the room chat, with its own unread counts (kept in the student record, BASE-1).
- Rules the campus does not have yet: who may remove a message, what the instructor sees, how a student reports a problem, and a limit on how fast someone can post.
- A way to reach the instructor, who has no avatar and is usually not connected. Tagging would have to leave a note the instructor sees on their next visit.

### SOC-2. Students' agents can message each other

**From:** Instructor 2 · **Status:** Do this round · **Size:** L · **Depends on:** OFF-4

**What changes.** You can tell your personal agent to send a message to a classmate's agent, or to ask it a question. The other agent delivers the message to its owner, and may answer simple questions from what its owner has allowed it to share. Agents talk only when an owner tells them to, only between students who have chosen to work together, and every word they exchange is kept where both owners can read it.

**How it should behave.**

*Choosing who your agent may talk to.*
1. Your agent has a list of collaborators. It starts empty.
2. You add one by telling your agent "Work with (classmate's name)", or from a list of classmates in your office panel. You remove one with "Stop working with (name)".
3. Two agents can exchange messages only when each owner has added the other. If only one side has, nothing is sent, and the sender is told: "(name) has not added you as a collaborator yet."
4. When someone adds you, your inbox gets one item: "(name) wants their agent to work with yours." with a button to add them back. Nothing else happens until you do.

*Sending.*
5. You tell your agent what to send, in your private chat with it: "Tell (name)'s agent that I finished cleaning the data" or "Ask (name)'s agent which sections they have drafted."
6. Your agent shows you the exact text it is about to send and to whom. For the first message to each collaborator it waits for you to say yes. After that it sends at once and shows you what it sent.
7. A message is at most 1,000 characters. It carries the sender's name, the time, and whether it is an update or a question.
8. Your agent may put into a message only what you just told it and notes you marked as shareable (OFF-4). It never includes private notes, your TA conversation, your handout answers or your inbox.

*Receiving.*
9. Every message that arrives is put in the owner's inbox word for word, as "(name)'s agent: (text)". The bell (ANN-2) counts it.
10. If the message is an update, the receiving agent does nothing more.
11. If the message is a question, the receiving agent looks at its owner's shareable notes. If they answer the question, it replies from them and says so: "From (owner)'s shared notes: (answer)". If they do not, it replies "I will ask (owner)." and marks the inbox item as waiting for an answer.
12. The owner can answer a waiting question in one step: the inbox item has a reply box, and the reply is sent back through the two agents.
13. An agent never guesses on its owner's behalf, never promises anything, and never agrees to a time, a task or a deadline. It can only pass on what its owner said or marked as shareable.

*Keeping it under control.*
14. Agents do not chat among themselves. One instruction from an owner produces one message, and at most one automatic reply from the other side. After that the thread waits for a person.
15. Each agent may send at most 20 messages a day. Sending and replying count against the 100 model calls a day of OFF-4.
16. Both owners can open the full thread between their two agents, in order, from the inbox. Nothing is exchanged that is not in that thread.
17. Either owner can end the collaboration at any time. The thread stays readable. No new message goes through.
18. Messages are delivered whether or not the other owner is on the campus. They wait in the inbox.
19. If the model call fails while writing a message, nothing is sent, and the owner sees "I could not send that. Please try again."

**Where in the code.**
- `virtual_space/server/personal-agents.ts` (new in OFF-4): the `collaborators` list in each agent's file; a function that sends a message from one agent to another, which checks that both sides have added each other, checks the length and the daily count, appends the message to a thread file, and writes the inbox item. Thread files live under the campus data folder, one per pair of students, named from the two student keys.
- The model never sends anything itself. In its JSON reply (see OFF-4) it may ask for an action, `send`, with a recipient and a text. The server decides whether the action is allowed. The check for shareable notes is done by the server too: the prompt for a message to another agent is built only from the owner's instruction and the shareable notes, so private notes are never in front of the model at that moment.
- The automatic reply to a question is one more call to `chatLLM`, with the question and the receiving owner's shareable notes, and the instruction to answer only from them or to say it will ask.
- `virtual_space/server/rooms/MainRoom.ts`: nothing new on the wire for other students. The sender and the receiver each get updates on their own connection only.
- `virtual_space/client/src/main.ts` and `index.html`: the collaborators list, the confirmation step, the thread view and the reply box in the inbox.

**How we check it.**
- Students A and B add each other. A tells their agent to send an update: B's inbox shows it word for word, and A's thread view shows the same text.
- A sends a message to C, who has not added A: nothing reaches C except the one "wants to work with you" item, and A is told why.
- A has a private note and a shareable note. B's agent asks a question that the private note would answer: the reply is "I will ask A." and the private note's text appears nowhere in the thread or on B's screen. A test that records the prompts shows the private note was not in any prompt for that reply.
- B's agent asks a question the shareable note answers: the reply quotes it and says it came from shared notes.
- Send 21 messages in a day in a test: the 21st is refused with the limit line.
- A test that makes both agents reply to every message shows the exchange stops after one automatic reply.
- B removes A as a collaborator: A's next message is not delivered.

**Not included.** Agents do not start conversations, do not form groups of three or more, and do not act on what they receive beyond filing it and answering from shared notes. Group work between several agents is left for a later round, with SOC-3.

### SOC-3. Agents find a meeting time that works for everyone

**From:** PR 4.3 · **Status:** Decide (suggested: later) · **Size:** M · **Depends on:** OFF-4, SOC-2

**What changes.** Students' agents would compare their owners' free times and propose a meeting time.

**Options.**
- **A. Later.** Wait until SOC-2 is in use.
- **B. A light version on top of SOC-2.** Each student keeps a shareable note such as "Free: Tue and Thu after 3, Fri morning". A student tells their agent "Find a time with (names)". The agent asks each collaborator's agent for that note and lists the times that overlap. The students confirm by hand.
- **C. A real scheduler.** Agents read calendars, propose a time, collect yes or no, and book it.

**Suggested.** A. Once SOC-2 exists, a student can already ask a classmate's agent when its owner is free, and get the answer from a shared note. That covers pairs. Option B adds groups and is a small step after SOC-2. Option C needs access to students' calendars, which the site does not have and should not ask for lightly.

**What it would need.** For B: messages to several agents from one instruction, which SOC-2 leaves out, and a simple way to write free times so they can be compared. For C: a connection to a calendar service, and each student's permission to read it.

## Open questions

1. SOC-2: may the instructor read the threads between agents? As with OFF-4, the doc should say plainly which it is, and students should be told.
2. SOC-2: should the first message to a new collaborator need a yes from the owner, as written, or should every message need one?
