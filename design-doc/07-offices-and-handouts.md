# 07. Student offices and handouts

Every student has an office on the campus. It is where your avatar appears when you sign in, and where your handouts are listed. This section covers the office, the handouts, visiting classmates, and a new resident: your personal agent.

## What exists now

### Offices

- The map has ten offices in a row along the top. Each has one door onto the hall.
- The instructor gives an office to a student in the site's settings. The sign on the office then shows the student's name. An office nobody holds shows a placeholder such as "STUDENT 7".
- You appear in your office each time you sign in. Your position is not remembered between visits.
- Any student can walk into any office. Nothing locks an office or asks the owner.
- If you stand anywhere outside your own office for 10 minutes without moving or chatting, the server walks your avatar home.
- Every office shows the same board in the side panel: the class announcements (section 06).
- A person who signs in but holds no office appears in the hall and has no handouts.

Code: `virtual_space/server/roster.ts` (`SLOTS`, `slotFor`, `homeRoomFor`); `virtual_space/server/map.ts` (`ROOMS`); `virtual_space/server/rooms/MainRoom.ts` (`onJoin`, `HOME_IDLE_MS`).

### Virtual students

Five of the ten offices have a virtual student written for them: an AI with a name and a short personality. A virtual student stands in its office only while no real student holds that office. It never moves. When you chat in its office, it replies, using the last few lines said in the room. It never speaks first.

Once a real student holds an office, its virtual student is gone. If all five of those offices are taken, there are no virtual students at all.

Code: `virtual_space/server/agents.ts` (`AGENTS`, `agentReply`); `virtual_space/server/roster.ts` (`standInSlots`).

### Handouts

A handout is a short text on one chapter, split into sections. Each section has a learning objective. The instructor prepares several versions of each section, written in different ways. Each student is given one version of each section, and the versions rotate so that classmates see different ones.

- **Where you find them.** The "Handouts" list is in the side panel, and only while you stand in your own office. Each handout shows its chapter and "X of N sections graded".
- **Opening one.** A handout opens as its own page in a new tab, with the text of your versions and math rendered.
- **Rating.** Under each section you give a grade from 1 to 5, pick tags from a fixed list when the grade is 3 or lower, and may write a comment. Every click is saved at once. There is no submit button.
- **What you get back.** Your own grades, tags and comments, shown again when you reopen the page. The site does not show you scores, class totals or a reply from the instructor.
- **What the instructor sees.** A page per handout with the grades, tags and comments, grouped by section, lowest grades first. Students are shown there by a code, and the instructor can switch names on.
- **New handouts.** Nothing tells you when a handout is added. You find it by walking into your office and looking.

Your answers are saved in one file per student per handout. The file name is a code made from your sign-in, not your name.

Code: `virtual_space/server/handouts.ts` (`resolveAssignment`, `saveRecord`, `studentHash`, `summarise`); `virtual_space/server/handout-render.ts`; `virtual_space/server/index.ts` (the `/api/handouts` and `/handout/:id` routes); `virtual_space/client/src/main.ts` (`renderHandouts`).

### What is not there

- No way to leave a note for a classmate in their office.
- No way to share how to reach you. The campus shows classmates your display name only.
- No agent of your own. A student's office is empty apart from the student.

## What students reported

- The Handouts list and the announcements board only appear while you stand in your own office, so homework notices are easy to miss. (PR 2.7)
- A student would like a menu beside the map with "Open my handouts". (Site PR 1.2)
- Students should be able to interact with each other: move to another student's room, and contact that student by email if they opt in. (PR 4.1) Walking into another office already works. Sharing contact details does not exist.
- At the end of the semester each student could get a personal summary that pulls together the feedback they received on their assignments, with strengths and areas to keep working on. (PR 6.7) The site holds no feedback given to students: on a handout, the student is the one who grades. So this needs either a different source or new data.
- Students should be able to send their agents to class and have agents talk to each other. (Instructor 1, Instructor 2) Both need each student to have an agent first.

## Proposed updates

### OFF-1. Open your handouts from any room

**From:** PR 2.7, Site PR 1.2 · **Status:** Do this round · **Size:** S · **Depends on:** PAN-3

**What changes.** The handout list is one click away wherever you are. It also stays in your office as it is today.

**How it should behave.**
1. The panel header has a "My handouts" button. It is there in every room.
2. Clicking it opens the same list you see in your office: each handout with its chapter and "X of N sections graded", each a link that opens the handout page in a new tab.
3. A handout you have never opened is marked "new". The mark goes away when you open it. New handouts also count in the bell in the header. ANN-2 (section 06) sets the rule for when a handout stops counting there.
4. The list uses the loading, empty and failed states of PAN-3, with Retry.
5. A person with no office sees the server's existing note that they are not on the roster.
6. The instructor does not get this button. The instructor's handout tools stay where they are.

**Where in the code.** `virtual_space/client/src/main.ts`: `renderHandouts` no longer depends on being in the home room; it draws into a panel that the header button opens, and into the office card as before. `virtual_space/client/static/index.html`: the button and the panel. `virtual_space/server/index.ts`: the `/api/handouts` reply gains `opened: true or false` per handout, which the server already knows from the student's response file. The body of that route moves into one function, `handoutListFor`, so the plain handouts page of WEB-1 (section 11) can call the same code. No new route.

**How we check it.**
- Stand in the Library and click "My handouts": the list appears with the right progress line.
- Upload a new handout as the instructor: the student's list shows it as "new" and the bell count goes up by one. Open it: the mark and the count go away.
- Stop the campus server's handout route in a test: the list shows the failed state with Retry.

### OFF-2. Share contact details with a classmate, if both opt in

**From:** PR 4.1 · **Status:** Decide (suggested: a smaller version) · **Size:** M · **Depends on:** BASE-1

**What changes.** A student may write one line about how to reach them. Classmates who have done the same can see it. Visiting an office already works and does not change.

**Options.**
- **A. Leave it.** Students meet in the hall or an office and swap details in the chat. Costs nothing. Nothing is remembered.
- **B. A contact card that both sides must switch on.** You write a line of your own, for example an email address or "find me after class". It is shown only to classmates whose own card is on. About a day of work.
- **C. Show every student's university address to the class.** The site would publish addresses the students did not choose to share. We do not suggest this.

**Suggested.** B. The student chooses the words, the default is off, and you see cards only if you share yours. That is the "opt in" the suggestion asks for, applied to both sides.

**How it should behave (option B).**
1. In your own office the panel has a "My contact card" box: a text field of up to 120 characters and a switch "Show to classmates who also share theirs". The switch starts off.
2. With your switch on, you see the card of any classmate whose switch is also on. The card appears in the panel when you stand in that classmate's office, under their name.
3. With your switch off, you see no cards, and nobody sees yours.
4. Turning your switch off hides your card at once. Your text is kept so you can turn it on again.
5. The site never fills the field in for you. It does not show your sign-in address to classmates.
6. The instructor can see which students have a card on, and can clear a card.

**Where in the code.** The card is two fields in the student record (BASE-1): `contact.text` and `contact.on`. `virtual_space/server/rooms/MainRoom.ts`: when a student enters an office, send the owner's card only if both switches are on. `virtual_space/client/src/main.ts` and `index.html`: the box in your own office, the card in a classmate's.

**How we check it.**
- Two test students, both on: each sees the other's card in the other's office.
- One on, one off: neither sees a card.
- A 200 character text is refused with a message that says the limit.
- No message from the server to another student ever contains a sign-in address. Check by reading the messages in the browser's network panel.

### OFF-3. An end-of-course summary of the feedback you received

**From:** PR 6.7 · **Status:** Do this round · **Size:** M · **Depends on:** TA-6, LIB-3

**What changes.** At the end of the course a student can ask for a one-page recap of their semester on the campus.

The suggestion asks for a summary of feedback the student received on assignments. The site has none of that. What it does hold about each student is their conversation with the TA, the readings they opened and the handouts they rated.

**Options.**
- **A. A recap from what the site already holds.** The topics you asked the TA about most, the questions you came back to, the readings you have not opened, your handout progress. Written by the model from your own records, shown only to you. About a day of work once TA-6 and LIB-3 exist.
- **B. A summary of instructor feedback.** The instructor would upload feedback for each student, and the site would summarize it. This is new private data on the site, with its own upload tool and its own rules about who may read it. Several days.
- **C. Leave it.**

**Chosen.** A now, with B noted for a later round. The site holds no assignment feedback yet, so a recap of the student's own activity is the useful version this round. A gives each student something useful for review in the last week and adds no new private data.

**How it should behave (option A).**
1. The "My conversations" page (TA-6) has a button "Write my semester recap".
2. The recap has four short parts: topics you asked about most; questions you asked more than once, as a hint of what to review; readings you have not opened yet, with links; handouts and how many sections you rated.
3. It is built from your own TA conversation, your student record and your handout files. Nothing from another student is used.
4. It takes one model call. While it runs the page shows "Writing your recap…". On failure it shows "Could not write the recap. Try again." and nothing is saved.
5. The recap is shown to you and can be downloaded as Markdown. It is not sent to the instructor.
6. You can ask for a new one at most once a day. The page says so.
7. The recap ends with one line: "Written by an AI from your activity on the campus. It can be wrong."

**Where in the code.** `virtual_ta/server/`: a new route that takes a session id and returns the recap, built from the session log with one call in `llm.ts`. `virtual_space/server/index.ts`: a route that looks up the signed-in student, adds the readings and handout facts, and calls the brain. The page is the one TA-6 adds.

**How we check it.**
- A test student with twenty logged questions on two topics gets a recap that names both topics.
- The recap of student A never contains text from student B's log. Check with two test students who asked about different, easily recognized topics.
- A second request on the same day is refused with a clear message.

### OFF-4. Each student gets a personal agent that lives in their office

**From:** Instructor 1, Instructor 2 · **Status:** Do this round · **Size:** L · **Depends on:** BASE-1

**What changes.** Every student who holds an office gets an AI agent of their own. It stands in the office, takes instructions only from its owner, and keeps notes for them. In this round it can do four things: remember what you tell it, take messages from visitors, attend class for you (CLS-1 in section 08), and pass messages to a classmate's agent when you tell it to (SOC-2 in section 10).

The agent is built on the machinery of the virtual students. A virtual student is already an AI that stands in an office and replies in the chat. A personal agent is the same kind of thing, with an owner, a memory and a few abilities.

**How it should behave.**

*Who it is.*
1. Each office that a student holds has one agent. Its label on the map is "(your name)'s agent" with the robot mark that virtual students carry.
2. It stands at a fixed spot in your office. It leaves only to attend class (CLS-1).
3. Offices nobody holds keep their virtual student, where one exists. Nothing changes for them.

*Talking to it.*
4. In your own office the chat box has a switch: "Everyone here" or "My agent (private)". It appears only in your own office.
5. With the switch on "My agent", your message and the agent's reply are shown only to you, even if a classmate is standing in your office. The lines are tagged "private".
6. While the agent works on a reply you see "(name)'s agent is thinking…". If the model fails you see "I couldn't work that out just now. Please try again." Your message is not lost from your screen.
7. Your private conversation with your agent is kept and shown again when you come back, the same way as your TA conversation (TA-5).

*What it remembers.*
8. You can tell it things to keep: "Remember that my project partner is (name)" or "Note: I want to review attention before the exam". It confirms in one line and keeps the note.
9. "What have you noted?" lists your notes. "Forget the note about (topic)" removes one.
10. You can give it a standing brief of up to 1,000 characters: what you want it to pay attention to. It uses the brief in everything it does for you, for example when it writes a class summary.
11. Notes are capped at 50 lines. At the cap, the agent asks which note to drop before adding another.
12. A note is private by default. You can mark a note as shareable ("you may share this with my collaborators"). Only shareable notes can ever be used in a message to another agent (SOC-2).

*Visitors.*
13. When a classmate chats in your office with the switch on "Everyone here", your agent does not answer course questions and does not talk about you. If the classmate addresses it, it replies with a fixed line, with no model call: "I work for (owner). I can take a message for them. Start your message with 'Message:'."
14. A message left this way goes to your agent's inbox with the visitor's name and the time.

*The inbox.*
15. In your office, the panel has a list "From my agent". It holds visitor messages, class summaries (CLS-1) and messages from classmates' agents (SOC-2), newest first.
16. New items are counted in the bell (ANN-2), so you see them from any room.
17. You can delete an item. The inbox keeps at most 100 items; the oldest fall off.

*Limits.*
18. The agent never acts on its own. It acts when its owner tells it to, and on the two standing jobs the owner switched on: attending class and receiving messages.
19. It does not answer course questions. If you ask one, it says "That is a question for the TA" and stops. The TA has the readings; the agent does not.
20. It takes instructions from its owner only. A visitor cannot give it orders, read its notes or its inbox.
21. Each student's agent may make at most 100 model calls a day. At the cap it says "I have reached today's limit. I will be back tomorrow."
22. The instructor's panel lists each agent with its call count for the day and can switch an agent off.

**Where in the code.**
- `virtual_space/server/agents.ts`: an agent definition gains an optional `owner` (the student key from BASE-1). At start, build one personal agent per assigned office, next to the existing list of virtual students. Add the prompt for a personal agent: fixed rules, the owner's brief, the notes, and the last lines of the private conversation.
- A new file `virtual_space/server/personal-agents.ts`: load and save one file per agent, `agents/(student key).json` under the campus data folder, holding `brief`, `notes`, `inbox`, the recent private conversation, the list of collaborators (SOC-2) and the day's call count. Writes use a temporary file and a rename, one at a time per file, as `handouts.ts` does.
- `virtual_space/server/rooms/MainRoom.ts`: the `chat` message gains a mode `agent` for students, accepted only when the sender stands in their own office. It replies to that client alone, the way `adminPrivateChat` answers the instructor alone today. Visitor lines that start with "Message:" are written to the inbox.
- The model's reply is asked for in a fixed JSON form: the text to say, plus an optional list of actions such as add a note, remove a note, or the actions of CLS-1 and SOC-2. The server checks every action against the rules above before doing it. A reply that is not valid JSON is treated as plain text with no actions.
- `virtual_space/client/src/main.ts` and `index.html`: the switch beside the chat input, the "From my agent" list, the brief editor.
- The model is called through `virtual_space/server/llm.ts` (`chatLLM`), which virtual students already use.

**How we check it.**
- As student A in A's office, tell the agent to remember a fact, reload the page, and ask what it has noted: the fact is listed.
- As student B standing in A's office, the private exchange between A and A's agent never appears. Check both the screen and the messages in the browser's network panel.
- As student B, ask A's agent what A has noted: the fixed line comes back, and the server log shows no model call.
- As student B, leave "Message: see you at 3": it appears in A's inbox with B's name, and A's bell count goes up.
- Restart the server: notes, brief and inbox are still there.
- Set the daily cap to 3 in a test: the fourth request gets the limit line and makes no model call.

**Not included.** The agent has no voice, does not browse the web and does not read your handouts or your TA conversation. It cannot be given new abilities by its owner in this round. Section 08 (CLS-2) and section 10 (SOC-3) describe what could come later.

## Open questions

1. OFF-4: may the instructor read a student's private conversation with their agent? Today every chat line on the campus is written to a server log the instructor can read. The doc should say plainly which it is. We suggest: the same rule as for TA conversations, stated on the welcome guide (CAM-1).
2. OFF-4: what should the agent be called on the map? "(name)'s agent" is the default. Students could also name their own.
3. OFF-4: is 100 model calls a day per agent the right cap?
