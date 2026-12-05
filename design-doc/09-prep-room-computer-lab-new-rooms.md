# 09. Prep Room, Computer Lab and new rooms

The bottom of the campus map has five rooms. This section covers the two that are not described elsewhere: the Prep Room, which is closed today, and the Computer Lab, which lists the project repositories. It also holds three proposals for new uses of rooms: student meetings, interview practice, and a quiz.

## What exists now

### The Prep Room

The Prep Room sits between the Classroom and the Library, seven tiles wide and six tall. You can see it, with a large desk, two sheets of paper and a plant, but you cannot go in.

- The room is sealed by a flag in the map file. While the flag is off, the room has no door, its sign reads "PREP ROOM 🚧", and it is marked closed in the room list sent to your browser.
- Clicking inside it adds a system line to your chat. The line says the room is under construction and that you cannot go in yet. Walking into its wall with the keyboard does nothing and says nothing.
- The hint text under the map says the Classroom and the Prep Room are closed. No reason or opening date is given anywhere. CAM-5 in section 02 fixes that.
- The Prep Room has no board (a board is the list of pinned notes that a room shows in the side panel).
- The map file says the flag is the only thing that needs to change to reopen the room: the door, the sign and the closed mark all follow from it.

Why it is closed: a comment in the map file records that the room existed only to put the TA into its "notes and slides" mode. The TA no longer changes mode by room (see "The TA skills these rooms were built around" below), so the room had no job left.

Code: `virtual_space/server/map.ts` (`PREP_ROOM_OPEN`, the `prep-room` entry in `ROOMS`, `DOORS`), `virtual_space/client/src/main.ts` (the click handler that checks `closed`, the `prep-room` branch of the furniture drawing), `virtual_space/client/static/index.html` (`#game-hint`), `virtual_space/scripts/integration.ts` (step 5 asserts that both rooms are sealed).

### The Computer Lab

The Computer Lab is open. Its door is in the hall wall, to the right of the Library. The sign reads "📌 COMPUTER LAB". Inside are four desks with monitors and a pin board. They are decoration: you cannot click them.

When you walk in, the side panel shows two things.

- **"💻 Project repositories".** One card for each repository: its name as a link that opens in a new tab, and a short description. A new deployment starts with two cards, the class project repository and the source of this website. If the list is empty, or if it could not be loaded, the panel shows the same text: "No project repositories posted yet."
- **"📌 Computer Lab board".** Notes the instructor has pinned to this room, newest first, each with a signature and a date. With no notes it shows "Nothing pinned yet." If the instructor pins a note while you are in the room, the list updates, and a chat line from the TA says a note from the instructor was pinned to the Computer Lab board.

The instructor edits the repository cards from the instructor's panel. Each save replaces the whole list. The server accepts at most 24 cards, each with a name (80 characters), a description (400) and a web address (300, http or https only), and names must be unique. Students cannot change the list.

What the Lab does not do:

- The server does not clone, read or check the repositories. A card is a link and nothing more.
- No agent stands in the Lab. Chat there reaches the other students in the Lab and gets no AI reply.
- The repository list is not tied to the room on the server. It is a web route that the page calls when you enter the Lab.

Code: `virtual_space/server/repos.ts` (`loadRepos`, `saveRepos`, `ensureReposSeeded`), `virtual_space/server/repos.json` (the two starting cards), `virtual_space/server/index.ts` (`GET /api/repos`, `POST /api/repos`), `virtual_space/server/map.ts` (the `computer-lab` entry, `hasBoard`), `virtual_space/server/boards.ts`, `virtual_space/client/src/main.ts` (`renderRepos`, `renderBoard`).

No update is proposed for the Computer Lab in this section. CAM-2 (section 02) adds it to the "Go to" menu, and PAN-3 (section 03) gives the repository list a real failure message with a Retry button.

### Chat inside a room

A meeting room would rest on the chat that every room already has, so here is what that chat does today.

- A message reaches everyone whose avatar is in the same room at that moment. It is cut to 500 characters.
- There is no voice and no video anywhere on the campus. The only microphone feature is the instructor's lecture microphone, which sends a text transcript to the TA brain.
- There are no private messages and no group chats. SOC-1 in section 10 covers group chats.
- A student who walks in later does not see what was said before. The server keeps the last 30 lines of each room in memory, but only as context for the virtual students. It never sends them to a browser.
- The panel does not show who is in the room with you.
- Every chat line is written to the server's log with the speaker's name, the room and the text. Chat is not private. The instructor has no avatar and sees live only the chat of the TA Office, where the TA stands.
- Two idle rules apply in every room. If you neither move nor type for 10 minutes while outside your own office, the server walks your avatar home. If you do not press a key, click, scroll or tap for 15 minutes, the page disconnects.
- Only the instructor can write on a board. A board holds at most 50 notes, and the oldest drop off. Boards are saved to a file and survive a restart.

Code: `virtual_space/server/rooms/MainRoom.ts` (`handleChat`, `deliverToRoom`, `pushHistory`, `HISTORY_LIMIT`, `HOME_IDLE_MS`, `handleAdmin` actions `post` and `unpin`), `virtual_space/server/boards.ts` (`postToBoard`, `MAX_ITEMS`), `virtual_space/client/src/main.ts` (`IDLE_MS`).

### The TA skills these rooms were built around

The bottom rooms used to select what the TA did: standing the TA in a room forced one of its skills. That mechanism is gone. The TA never leaves the TA Office, and the campus sends no skill with a chat message.

The TA brain still contains five skill functions: `coach`, `classroom`, `author`, `review` and `announce`. Only `coach` can be reached. A constant in the router forces every message to `coach`, and while it is set the brain also ignores a skill named in the request. The other four cannot be reached by any student or by the instructor.

The `classroom` skill belongs to section 08. The other three would do this:

- **`author`** drafts lecture notes in Markdown, or a slide deck as one HTML file, from a named reading or from a transcript. This is the "notes and slides" mode the Prep Room was built for. It writes its files to a folder that the campus server has no route for, so a student could not open a deck it made.
- **`review`** reads the changes in a GitHub pull request and gives feedback in the chat. It never posts to GitHub.
- **`announce`** drafts a short class announcement from a link or an instruction. The campus stopped using it: the instructor's text is now pinned exactly as typed.

Not verified: that the Computer Lab was the room that selected `review`. The current code no longer records which room selected which skill, except for the Prep Room comment quoted above.

Code: `virtual_ta/server/router.ts` (`SINGLE_SKILL`, `route`), `virtual_ta/server/index.ts` (the `POST /api/chat` handler, `forcedOk`), `virtual_ta/server/skills/author.ts`, `virtual_ta/server/skills/review.ts`, `virtual_ta/server/skills/announce.ts`, `virtual_space/server/ta.ts` (`taChat`, which sends no skill), `virtual_space/server/map.ts` (the comment at the top of the file).

### What is missing

- There is no room where students are meant to meet.
- There is no way for a student to write anything that stays: no student notes, no student board posts.
- There is no scheduling of any kind. The site knows class dates, not student calendars.
- There is no agent other than the TA and the virtual students, and none of them can run a scripted activity such as an interview or a quiz.
- There is no quiz, no scoring and no leaderboard. The nearest machinery is the handouts: the instructor uploads a bundle, each student's answers are saved in their own file, and the instructor has a results page (section 07).

## What students reported

- The Prep Room could be a place where students hold virtual meetings, and where agents work out a meeting time that suits everyone (PR 4.3). Today the room is sealed, and the campus has text chat only. The meeting place is RMS-1 below. Finding a time by agents is SOC-3 in section 10.
- The Classroom and the Prep Room look closed with no reason, so students may think something is broken (PR 7.3). This happens because the closed state is only a construction mark on the sign and one chat line after a click. CAM-5 in section 02 owns the fix. RMS-1 changes what the sign should say.
- Add an interview prep room, where an agent runs mock interviews for roles such as AI engineer, asks technical and behavioral questions, and gives honest feedback afterward (PR 6.2). Nothing like it exists. The TA has one reachable skill, and it answers from the course readings.
- Run a friendly monthly quiz on AI concepts and real-world applications, perhaps with a small prize for the top one or two scorers (PR 6.1). Nothing like it exists.

## Proposed updates

### RMS-1. Use the Prep Room for student meetings

**From:** PR 4.3 · **Status:** Decide (suggested: a smaller version) · **Size:** S · **Depends on:** none

**What changes.** The Prep Room opens as an ordinary room where students meet and talk by text. It gets a board that students can write on, so a meeting can leave notes behind.

**Options.**

- **A. Leave it closed.** No work. CAM-5 gives the closed sign a reason. Students who want to meet use the hall or an office, as they can today.
- **B. Open it as a text meeting room with a notes board.** About a day of work. No new server, no AI call, no cost per use. Students get a named place to meet and a way to keep what they decided. There is no voice, no video and no booking.
- **C. A full meeting room.** B, plus voice or video, plus agents that find a meeting time (SOC-3 in section 10). Voice and video need a media service outside the two servers, and nothing in the code is a start on it. Finding a time needs each student's personal agent (OFF-4) and their calendars.

**Suggested.** B. It answers the first half of the suggestion with parts the campus already has: a room, room chat and a board. The second half, finding a time, stays with SOC-3.

**Until it opens.** CAM-5 shows a reason on each closed room. For the Prep Room the text should be: "The Prep Room is closed for now. It will reopen as a meeting room for students." If option A is chosen, the second sentence is dropped.

**How it should behave.**

1. The Prep Room has a door in the hall wall above its middle column. The sign reads "📌 PREP ROOM" with no construction mark. Clicking inside the room walks you there.
2. Any student can walk in. There is no lock, no booking and no limit on how many are inside, beyond the limit on the whole campus.
3. Chat works as in every other room: it reaches everyone whose avatar is in the Prep Room, and nobody else. No agent stands in the room, so no AI replies.
4. While you are in the Prep Room, the side panel shows, in this order:
   - a line "In the room now:" followed by the display names of the students inside, in alphabetical order. When you are alone it reads "In the room now: only you." The line updates when someone enters or leaves.
   - a line "Chat here reaches everyone in the room. It is not private and it is not kept. Put what you want to keep in a note."
   - a heading "📝 Meeting notes", a text box with the placeholder "Add a note for the group", a counter such as "0 / 1000", and a button "Post".
   - the notes, newest first. Each shows its text, the author's display name, and the date and time.
5. A note is 1 to 1000 characters. The box does not accept more than 1000. The server trims the text and cuts it at 1000 as well.
6. The server accepts a note only from a student whose avatar is in the Prep Room at that moment. It signs the note with the name it holds for that student. The browser never sends a name.
7. A student can post one note every 30 seconds. A note sent sooner is refused.
8. When a note is accepted, the box clears, and everyone in the room sees the note at the top of the list without reloading. When a note is refused, the text stays in the box and a system line gives the reason: "Walk into the Prep Room to post a note.", "A note cannot be empty." or "Wait a moment before posting another note."
9. Note text is shown as typed. The board's existing small formatting applies (bold, inline code, links that open in a new tab). HTML in a note is shown as text and is never run. The same holds for the author's name.
10. Notes are saved with the other boards and survive a restart. The board keeps the newest 50 notes.
11. The instructor sees the Prep Room in the board list of the instructor's panel, can remove any note there with the existing remove button, and can pin a note of their own. When the instructor removes a note, students in the room see it go.
12. The two idle rules stay as they are. Posting a note counts as activity for the 10 minute rule, as chatting does.
13. The hint text under the map no longer says the Prep Room is closed. The welcome guide (CAM-1) and the "Go to" menu (CAM-2) list the Prep Room as "Prep Room: meet classmates".

**Where in the code.** All of it is on the campus server and the campus page. The TA brain is not touched.

- `virtual_space/server/map.ts`: set `PREP_ROOM_OPEN` to true and add `hasBoard: true` to the `prep-room` entry in `ROOMS`. The flag adds the door to `DOORS` and removes the closed mark and the construction mark from the label. `boardFeedOf` then gives the room its own feed, named after the room id. `POST_TARGETS` picks up every room with its own board, so the instructor's board list gains the Prep Room with no other change.
- `virtual_space/server/rooms/MainRoom.ts`: a new room message `note` with `{ text }`, registered beside `chat`, and a handler `handleNote`. It ignores the instructor (who uses `post`), finds the sender's avatar, checks with `roomAt` that it stands in `prep-room`, applies the length and 30 second rules, calls `postToBoard` with the student's display name, writes a `board_note` log line, and then calls `sendFeedToViewers` and `sendAdminFeeds`. It answers the sender with a new message `noteAck` holding `ok` and a reason. The time of each student's last note is kept in memory, keyed by the sign-in identity the server already holds for each connection (`identities`), so a reload does not reset it.
- `virtual_space/server/boards.ts`: no change. A student note is a board item like any other.
- `virtual_space/client/src/main.ts`: in `renderBoard`, when the room is `prep-room`, show the presence line, the reminder line and the note form, and title the list "📝 Meeting notes". Send `note` on Post and wait for `noteAck` before clearing the box. The presence line is worked out in the browser from the avatar positions it already receives (`world`, `moved`) and the room rectangle (`roomInfoAt`). Add a pin board to the `prep-room` branch of the furniture drawing.
- `virtual_space/client/static/index.html`: markup for the presence line and the note form inside `#board-card`, and the new wording of `#game-hint`.
- `virtual_space/scripts/integration.ts`: step 5 keeps its sealed-room checks for the Classroom only, and gains the checks below.

If LIB-5 (a student discussion board, section 05) is approved, students' posts to a board should be built once. LIB-5 then owns the message and its rules: `forumPost` with a `feed`, saved in the forum file. RMS-1 only adds the feed `prep-room` to the feeds LIB-5 accepts, used without replies, and the `note` message described above is not built.

**How we check it.**

- A test script joins as two students. The room list has no closed mark on the Prep Room and the door list holds its door. Both students send `goto` to the room's middle and arrive.
- Student A chats in the Prep Room. Student B, in the room, receives the line. A third student in the hall does not.
- Student A sends `note`. Both A and B receive a `board` message for the Prep Room whose first item has A's text and A's display name.
- A `note` sent from the hall is answered with `noteAck` and `ok: false`, and the board does not change.
- A note of 1001 characters is stored with 1000. A second note within 30 seconds is refused.
- After a server restart with the same data folder, the note is still on the board.
- The instructor removes the note. A and B receive a `board` message without it.
- In a browser: a note containing `<b>bold</b>` and a script tag shows those characters as text. The presence line changes when a second student walks in and when they leave. The sign has no construction mark. The hint text does not call the room closed.

**Not included.**

- Voice, video and screen sharing.
- Booking the room or finding a time. See SOC-3.
- Chat history for people who arrive late. The notes board is the record. SOC-1 in section 10 has an option that keeps each room's recent chat. If that is built, the Prep Room gets it too.
- Editing or deleting your own note. The instructor can remove a note.
- A private room. Anyone can walk in and read along, and chat is logged as it is everywhere.

### RMS-2. An interview practice room with a mock interviewer

**From:** PR 6.2 · **Status:** Not this round · **Size:** L · **Depends on:** OFF-4, TA-9

**What changes.** A room where an AI interviewer runs a mock interview for a role such as AI engineer: it asks technical and behavioral questions one at a time, then gives feedback on the answers.

**Options.**

- **A. Later.** No work now. The idea stays on the list.
- **B. A pinned list of practice questions.** A few minutes of the instructor's time. The instructor pins interview questions to a board, and students practice with each other in the Prep Room (RMS-1). No AI.
- **C. Build the interviewer.** Several days. See what it would need below.

**Chosen.** A, with B as something the instructor can do at any time. A mock interviewer is cheaper to try later as an instruction to each student's personal agent (OFF-4) than as a new room now.

**What it would need.**

- A new skill in the TA brain: a prompt for an interviewer, a way to hold the state of an interview across many turns (which question, what was answered), and a rule for the feedback at the end.
- A way to reach a second skill. Today the router forces `coach`, so the brain would need its router back, or a skill chosen by the room.
- A body for the interviewer. The TA never leaves the TA Office, so this is a new agent standing in a room, built like the virtual students.
- Several students at once. Each agent answers one message at a time today. TA-9 solves this for the TA and would have to cover the interviewer too.
- A source of questions and a standard for "honest feedback". The TA is grounded on the course readings and is told never to invent facts about the course. Interview questions and hiring standards are not in the readings, so the feedback would rest on the model's general knowledge with nothing to check it against.

**Why it waits.** It is outside the course material, it needs a second skill and a second agent body, and this round already rebuilds how agents work (OFF-4, TA-9). Once each student has a personal agent (OFF-4), a mock interview could be an instruction to that agent, with no new room at all. That is the cheaper path to try first.

### RMS-3. A monthly AI quiz

**From:** PR 6.1 · **Status:** Not this round · **Size:** M · **Depends on:** none

**What changes.** Once a month, students take a short quiz on AI concepts and real-world uses. The top scorers are shown, and the instructor may give a small prize.

**Options.**

- **A. Later.** No work now. Plan it for the start of a semester.
- **B. Build it now.** About a day or more, plus the instructor's time to write or check questions every month.

**Chosen.** A. The semester is ending, so a monthly quiz would run at most once now; it fits the start of the next course.

**What it would need.**

- Questions. Either the instructor writes them, or the model drafts them from the readings and the instructor checks every one before it goes out. A wrong answer key in a scored quiz is worse than no quiz.
- A quiz format and an upload, like a handout bundle: questions, choices, the right answers, an opening and a closing date. The answer key must stay on the server.
- Scoring and saved answers, one small file for each student, as the handouts already do.
- A place to show results: the student's own score, and a top list. The top list shows the five best scores. A name appears next to a score only if that student agreed to be listed. Otherwise the row reads "A classmate".
- A room or a page to take it in. An ordinary page, like a handout page, works better than the map for a timed set of questions.
- A decision on prizes. That is the instructor's call, not a software feature.

**Why it waits.** A monthly quiz needs several months ahead of it, and this draft is written at the end of the semester. It fits the start of a course, when it can run three or four times. Nothing in this round depends on it.

## Open questions

1. RMS-1: should the room keep the name "Prep Room", or be renamed "Meeting Room" when it opens?
2. RMS-1: is it acceptable that a student cannot delete their own note in this version, with the instructor removing notes on request?
3. RMS-1: should the instructor be able to read Prep Room chat live, as they can in the TA Office, or only the notes board?
