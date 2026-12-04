# 06. Announcements and deadlines

This section covers how course news and dates reach you: the instructor's announcements, the course schedule, and what tells you that something is new. It also owns the course dates that other sections read: which days class meets, which classes are cancelled, what is due and when, and what "today" means.

## What exists now

### Announcements

- The instructor writes an announcement in the instructor's panel, in the box "📌 Pin to a board", with the board set to Announcements. The text is stored word for word, up to 4,000 characters. There is no title box.
- A post is saved with four fields: an id, the signature (the instructor's display name and the word "Instructor"), the text, and the time it was posted. Nothing else: no title, no date other than the posting time, no expiry.
- The feed keeps the newest 50 posts. The instructor can unpin a post and cannot edit one.
- The announcements are shown on the board in every student office, newest first, under "📌 Announcements board". They are not shown in the hall, the Library, the Computer Lab or the TA Office.
- When an announcement is pinned, everyone connected at that moment gets one system line in the chat, in any room. It says there is a new announcement on the office board. It does not carry the announcement's text.
- That line is not saved. A student who was offline gets no notice later. It scrolls away with the chat and is gone after a reload.
- Nothing marks an announcement as unread. Every post shows its time, and nothing records what you have seen.
- A person who is signed in but has no office starts in the hall and sees no announcements until they walk into an office.
- The newest announcements, at most 10 and at most 1,500 characters, are sent to the TA brain with every question, so the TA can use them. What the TA does with them is section 04 (TA-1).

Code: `virtual_space/server/boards.ts` (`BoardItem`, `postToBoard`, `removeFromBoard`), `virtual_space/server/map.ts` (`ANNOUNCEMENTS`, `OFFICES`, `POST_TARGETS`, `boardFeedOf`), `virtual_space/server/rooms/MainRoom.ts` (`handleAdmin`, `instructorSig`, `checkBoards`, `sendBoard`, `sendFeedToViewers`, `bulletin`), `virtual_space/client/src/main.ts` (`renderBoard`, the `notice` handler).

### The course schedule

- The schedule is one reading in the TA brain: a Markdown file that the instructor uploads with the checkbox "this is the course agenda" ticked. One reading carries that mark. Uploading a new agenda removes the mark from the earlier upload.
- The file must hold a table with a Date column. The brain reads six columns by their header names: Date, Week, Lecture, Content, Homework, Topic. Other columns are ignored.
- A date must be written with the year, for example `2026/08/24`. A row whose date cannot be read is left out and reported in a list of problems. Today that list reaches only the server log and the reply of the schedule route. No screen shows it.
- A blank Topic cell takes the topic of the row above. A row counts as "planned" when its Content or Homework cell holds something.
- The campus server passes the parsed rows to the browser through `GET /api/agenda`.
- The only place a student sees the schedule in the panel is the Library: up to two "up next" rows above the shelf, each with a date, the session's content, and the Homework cell after the word "due". The agenda also sits on the shelf as a reading.
- "Today" is taken as the UTC date, in the browser for the "up next" rows and in the TA brain for the TA's prompt. In the evening in US Central time, UTC is already on the next day, so today's class drops off the list.
- There is no cancelled flag. A cancelled class is known only if someone rewrites the row's Content cell or pins an announcement.
- There is no due date as a field. The Homework cell is free text on the row of a class meeting.
- When the TA brain is down, the schedule route answers with an error status and no rows, and the "up next" rows are simply missing.

Code: `virtual_ta/server/agenda.ts` (`parseAgenda`, `loadAgenda`, `AgendaRow`), `virtual_ta/server/materials.ts` (`saveUpload`, `isPinned`), `virtual_ta/server/index.ts` (route `GET /api/agenda`), `virtual_ta/server/skills/coach.ts` (`scheduleBlock`), `virtual_space/server/ta.ts` (`taAgenda`), `virtual_space/server/index.ts` (route `GET /api/agenda`), `virtual_space/client/src/main.ts` (`renderUpNext`).

### Handouts and other notices

- The Handouts list appears only in your own office. A new handout has no mark, and nothing tells you it was added. OFF-1 (section 07) makes the list reachable from every room.
- A post on the Library board or the Computer Lab board is announced by one chat line in that room only.
- The site sends no email. There is no mail code on either server.
- Nobody can leave a message in a student's office today. Offices have no board of their own, and chat is not kept.

Code: `virtual_space/client/src/main.ts` (`renderHandouts`), `virtual_space/server/index.ts` (route `GET /api/handouts`).

## What students reported

- The announcements board and the Handouts list only appear while you stand in your own office, so homework notices are easy to miss. A student asks for a notices bell with an unread count in the panel header, and a "This week" line with the topic, what is due and a link to the outline. (PR 2.7)
- Show the latest three to five announcements in the side panel, with titles and dates. Clicking one opens its details. Keep the empty message when there are none. (PR 1.4) An announcement has no title today, only text.
- Put announcements at the top of the side panel in every room, for example "No class on Dec 2" or "Assignment 3 due today", newest first, with new ones highlighted. (PR 5.1)
- Class cancellations, deadline changes and the next assignment should be at the top, with a link to the latest lecture notes for a student who missed class. (Site PR 1.3)
- A student asked the TA "Is there class today?" on a day when class had been cancelled, and the TA said yes. (PR 2.1) The schedule has no way to mark a class cancelled. The TA's side of this is TA-1 in section 04. The cancelled flag it needs is defined here.
- Add a calendar inside the Classroom so students can stay up to date and see deadlines. (PR 4.2) The Classroom is closed, and the schedule has no due dates to put on a calendar.
- If someone leaves you a message in your office and you have not seen it for more than three days, the site could send you an email. (PR 6.5) Neither half exists: there are no office messages and no email.

## Proposed updates

### Course dates: the fields other sections read

This is not an update of its own. It is the shared definition that ANN-3, ANN-4, LIB-1 (section 05), TA-1 (section 04) and WEB-1 and WEB-2 (section 11) read. It is built as part of ANN-3.

**The schedule stays where it is.** It is still the agenda table in the TA brain, uploaded by the instructor. Three optional columns are added. An agenda without them works as it does today.

| Column | New? | What the instructor writes |
|---|---|---|
| Date, Week, Lecture, Content, Homework, Topic | no | As today. |
| Status | yes | Blank when class meets. `cancelled` for a class that is called off. `no class` for a date with no meeting: a holiday, or a row that is there only to carry a due date. |
| Note | yes | One line shown with a cancelled class or a day off, for example "Watch the recording". |
| Due | yes | What is due on this date. Items are separated by `;`. An item is plain text, or one Markdown link such as `[HW 3](https://...)`. |

**What each row gains.** The rows in the schedule reply keep every field they have now and gain four:
- `status`: `""`, `"cancelled"` or `"no-class"`. Any other word in the Status cell is treated as blank and reported as a problem.
- `note`: the Note cell.
- `due`: a list of `{ title, link }`. `link` is empty for a plain item. A link must start with `http://`, `https://` or `/`. Any other link is kept as text and reported as a problem.
- `topics`: the Topic cell split at commas. A blank cell takes the topics of the row above, as today. A cell that holds only `-` means no topic for that row and is not carried down.

**What "today" means.** Today is the calendar date in US Central time, the course's own time zone. The TA brain works it out for each request. The time zone is one named constant in `virtual_ta/server/agenda.ts`. No part of the site uses the UTC date or the browser's clock to decide what is current.

**What "this week" means.** A week runs Monday to Sunday. From Monday to Friday, the current week is the one that holds today, and its label is "This week". On Saturday and Sunday it is the week that starts the coming Monday, and its label is "Next week".

**What the schedule reply gains.** Next to `rows` and `problems`:
- `source`: the id and title of the agenda reading, so a page can link to the full outline.
- `now.today`: today's date as `YYYY-MM-DD`.
- `now.week`: `{ start, end, label }`.
- `now.topics`: the topics of the class meetings in that week (rows with a blank status), each once, in date order.
- `now.cancelled`: the cancelled classes from today to the end of that week, each `{ iso, note }`.
- `now.nextDue`: the first date on or after today that has something due, as `{ iso, items }`, or nothing when no due date is left.

**Where the instructor edits it.** In the agenda Markdown file, uploaded through "Add course material" with the agenda checkbox ticked. Keep the same file name each time: the id comes from the file name, so the same name replaces the old agenda. After an agenda upload, the status line in the upload box reads, for example, "Agenda saved: 45 dates, 6 due items, 1 cancelled class." and lists every problem line the parser reported.

**Where in the code.** `virtual_ta/server/agenda.ts`: the new columns in `parseAgenda`, the new row fields, a `courseToday` function, and a function that builds `now`. `virtual_ta/server/index.ts`: `GET /api/agenda` returns `source` and `now`; the upload reply carries the summary when the upload is an agenda. `virtual_space/server/ta.ts`: `TaAgendaRow` and the reply type gain the fields. The campus route passes the reply through unchanged.

### ANN-1. Announcements at the top of the panel in every room, not only in offices

**From:** PR 1.4, PR 5.1, Site PR 1.3 · **Status:** Do this round · **Size:** M · **Depends on:** none

**What changes.** The latest announcements sit near the top of the side panel in every room, each with a title and a date. The full list is one click away. An announcement gains a title. The office board stops repeating the same list.

**How it should behave.**
1. Under the panel header, in every room, a card titled "Announcements" shows the latest three that have not ended (rule 13), newest first. Three, not five, to leave height for the chat.
2. Each is one line: the title, then the date it was posted, for example "No class on Dec 2 · Mon, Nov 30". A long title is cut with "…". The date is the US Central date.
3. Clicking a line opens it in place: the full text, the signature and the time. Clicking again closes it.
4. When there are more than three, a link under them reads "All announcements (7)". It opens the full list in a panel over the side panel, newest first, with a close button. Esc closes it.
5. With no announcements, or none that have not ended, the card reads "Nothing pinned yet.", as the office board does today.
6. The card folds to its title bar like the other cards (PAN-1, section 03).
7. The instructor's Pin box gains a title box, at most 80 characters, with the placeholder "Title students will see". For the Announcements board, when the title is left empty the server uses the first line of the text, cut at 60 characters at a word end. Older posts with no title are shown the same way.
8. When an announcement is pinned or unpinned, every connected client's card updates at once, in any room.
9. The chat line sent to everyone on a new announcement becomes "New announcement: (title)".
10. A person with no office sees the card like everyone else.
11. In student offices the room card no longer lists the announcements. Your own office keeps its Handouts list. In a classmate's office the room card is hidden unless another update puts something in it (section 07).
12. The hint under the map no longer says that your room has an announcements board.
13. The instructor's Pin box gains an optional "Show until" date and time. When only a date is given, the time is 11:59 pm US Central on that date. When the time passes, the announcement leaves the card by itself, with no reload, and stops counting on the bell (ANN-2). It stays in "All announcements", marked "ended". With no "Show until", an announcement stays until it is unpinned, as today.

**Where in the code.**
- `virtual_space/server/boards.ts`: `BoardItem` gains an optional `title` and an optional `until` (a time); `postToBoard` takes them. The date is the `ts` field that already exists.
- `virtual_space/server/rooms/MainRoom.ts`: `handleAdmin` reads `title` and `until` on the `post` action and applies the defaults; a new room message `announcements { items }` is sent to each client in `onJoin` and to everyone after a post or an unpin; the `board` message gains `feed`, so the client can tell an office board from a room's own board; `bulletin` puts the title in front of the text it sends to the TA.
- `virtual_space/server/index.ts`: a new route `GET /api/announcements` returns the same list. The plain pages of WEB-1 read it, and so can a test script.
- `virtual_space/client/src/main.ts` and `index.html`: the card, the full list, the title box, the "Show until" box, a timer that takes an announcement off the card when its `until` passes, and `renderBoard` leaving out the pinned list when `feed` is the announcements feed.

**How we check it.**
- Pin an announcement with a title while one student stands in the Library and another in the hall: both see it at the top of the card within a second, with today's date, and both get the chat line with the title.
- Pin four: the card shows three and "All announcements (4)". The link opens all four.
- Pin one with no title and two lines of text, "No class on Dec 2" and "Watch the recording.": the line reads "No class on Dec 2".
- Unpin one: it leaves every client's card.
- Join as a student who was offline during all of this: the card shows the same three.
- Walk into your own office: the Handouts list is there, and the announcements are not listed a second time.
- Pin one with "Show until" one minute ahead: when the minute passes it leaves every client's card with no reload, and "All announcements" still lists it, marked "ended".
- Pin one with a "Show until" date and no time: it is on the card at 11:58 pm US Central that day and gone at 12:00 am.

**Not included.** Marking what is new (ANN-2). Editing a pinned announcement.

### ANN-2. A notices bell with an unread count

**From:** PR 2.7, PR 5.1 · **Status:** Do this round · **Size:** M · **Depends on:** BASE-1, ANN-1, OFF-1

**What changes.** The panel header gets a bell with a number: how many announcements you have not seen plus how many handouts are new to you. The site remembers what you have seen, so the number is right when you come back after being offline.

**How it should behave.**
1. The bell is in the panel header in every room. With nothing unread it shows no number. Otherwise it shows the count, and "9+" above nine.
2. An announcement is unread until you have seen it. A handout counts until you have seen it in the bell's list or opened it.
3. Clicking the bell opens the notices list over the side panel. It has two parts. "Announcements" holds every announcement, newest first, with the unread ones marked "new". "Handouts" holds the handouts that still count, each a link that opens the handout in a new tab.
4. Opening the list marks everything in it as seen. The "new" marks stay on screen until the list is closed, so you can tell which ones were new. The number on the bell clears at once.
5. Opening one announcement in the card of ANN-1 marks that one as seen.
6. In the card of ANN-1, an unread announcement is shown in bold with a dot in front. This is the highlight PR 5.1 asks for.
7. What you have seen is saved in the student record (BASE-1), in two fields: `announcementsSeen` and `handoutsSeen`, each a list of ids. Ids of announcements that have been unpinned are dropped from the list.
8. On your first visit every announcement on the feed counts as unread.
9. A student who was offline when something was pinned sees the count as soon as they next join.
10. While you are connected, a new announcement raises the count at once. A new handout raises it within a few seconds, with no reload.
11. A person with no office has no handouts, so only announcements count for them.
12. The instructor sees no bell.
13. The bell is a button that a keyboard can reach. Its label for screen readers is "Notices, 3 unread" or "Notices, none unread" (PAN-6, section 03).
14. Other sections can add kinds of notice to the same bell and list. OFF-4 (section 07) adds items from your agent, and LIB-5 (section 05) adds replies to your questions. Each brings its own rule for "seen".

**Where in the code.**
- `virtual_space/server/rooms/MainRoom.ts`: a new room message `markSeen { announcements, handouts }`. The server keeps only ids that exist, adds them to the sender's record, saves it, and sends the record back in the way BASE-1 defines.
- `virtual_space/server/index.ts`: after a handout upload succeeds, tell the room, which sends every client a new message `handoutsChanged`. This needs a small event emitter shared by `index.ts` and `MainRoom.ts`, the same one LIB-3 needs.
- `virtual_space/client/src/main.ts` and `index.html`: the bell, the count, the list, the bold lines. The count is worked out in the browser from three things it already holds: the announcements feed (ANN-1), the handout list with its `opened` flag (OFF-1), and the record.

**How we check it.**
- A new student joins with three announcements pinned: the bell shows 3. Open the list: three "new" marks, and the bell shows no number. Close it, reload: still no number.
- While the student is disconnected, pin one more. The student joins: the bell shows 1.
- While the student stands in the Library, upload a handout as the instructor: the bell goes up by one within a few seconds. Open the handout from "My handouts" without opening the bell: the bell goes down by one.
- Unpin an unread announcement: the count goes down by one.
- A second student's count does not change when the first student opens the list.

**Not included.** Sound, browser notifications, and email (ANN-5).

### ANN-3. A "This week" line: the topic, what is due, a link to the outline

**From:** PR 2.7, Site PR 1.3 · **Status:** Do this round · **Size:** M · **Depends on:** ANN-1

**What changes.** One line above the announcements, in every room, says what the course is doing this week, whether a class is cancelled, what is due next, and links to the full outline. It is built from the schedule. This update also builds the schedule fields defined in "Course dates" above, and it replaces the "up next" rows in the Library.

**How it should behave.**
1. The line starts with the label from the schedule, "This week:" or "Next week:".
2. Then the topics of the week. A topic that starts with a digit is written with the word "Topic" once: "Topic 3b, 3c". A named topic is written as it is: "Attention". When the week has no topics, the line shows the Content cell of the next class meeting that has one. When no class meeting is left, it reads "no class meetings".
3. Then each cancelled class from today to the end of the week, in a warning color: "No class Wed, Dec 2". Hovering or focusing it shows the note.
4. Then the next due date: "Due Fri, Dec 4: HW 3". When the date is today it reads "Due today: HW 3". A due item with a link is a link that opens in a new tab. Two items on that date are both shown. With more, the line shows the first and "+2 more".
5. Then a link "Outline", which opens the agenda reading in a new tab.
6. The parts are separated by " · ". A full line looks like: "This week: Topic 3b, 3c · No class Wed, Dec 2 · Due Fri, Dec 4: HW 3 · Outline".
7. The line takes at most two rows of text in the panel. What does not fit is cut with "…".
8. The schedule is fetched when you join and each time you enter the Library. A new day starts at midnight US Central.
9. When no agenda is marked, the line is not shown. When the schedule cannot be loaded, the line reads "Could not load the schedule. Retry" (PAN-3, section 03).
10. The "up next" rows above the Library shelf are removed. The line carries the same news in every room.
11. Marking a class `cancelled` also pins an announcement by itself. After an agenda upload, for each `cancelled` row dated today or later that has no such announcement yet, the campus server pins one to the Announcements board: the title "No class on Wed, Dec 2", the row's Note as the text (or "Class is cancelled." when the Note is empty), the instructor's signature, and "Show until" the end of that date (ANN-1, rule 13). Uploading the same agenda again pins nothing new. If a later upload clears that row's Status, the announcement is unpinned.

**Where in the code.** The TA brain and campus server changes listed under "Course dates". `virtual_space/client/src/main.ts`: a new `renderThisWeek` that reads `now` and `source` from `GET /api/agenda` and checks the reply's status; `renderUpNext` and its call in `renderShelf` are removed. `virtual_space/client/static/index.html`: the line, placed in the same card as the announcements, above them, and outside the part that folds. `virtual_space/server/index.ts`, route `POST /api/materials`: after an agenda upload succeeds, read the rows and pin or unpin the cancelled-class announcements of rule 11 through `virtual_space/server/boards.ts`. Each such post carries the row's date in a field `agendaDate`, so a second upload can tell it is already pinned.

**How we check it.**
- A unit test for `parseAgenda`: an agenda with the three new columns gives the right `status`, `note`, `due` and `topics`; an agenda without them parses as before; a Status of "maybe" is reported as a problem.
- A unit test for "today": at 01:30 UTC on Dec 2, `courseToday` returns Dec 1.
- A unit test for the week: on a Friday the label is "This week"; on the Saturday after it the label is "Next week" and `now.topics` come from the following Monday's week.
- With a test agenda and a fixed date, the line reads exactly as in rule 6.
- Mark Wednesday's row `cancelled`, upload the agenda, rejoin: the line shows "No class Wed, Dec 2".
- Mark Wednesday's row `cancelled` with the Note "Watch the recording" and upload: one announcement "No class on Wed, Dec 2" appears in every client's card with that text. Upload the same agenda again: still one. Clear the Status cell and upload: the announcement is gone.
- Upload an agenda with a date written without the year: the upload status names the line.
- Stop the TA brain: the line reads "Could not load the schedule. Retry". Start it and press Retry: the line fills.

**Not included.** The TA's use of the dates (TA-1). The full list of dates (ANN-4). A link to the latest lecture notes: the "This week" mark on the Library shelf (LIB-1) covers it.

### ANN-4. A calendar of deadlines

**From:** PR 4.2 · **Status:** Decide (suggested: a smaller version, with ANN-3) · **Size:** S · **Depends on:** ANN-3

**What changes.** Students get one place that lists what is due and when. The question is what shape it takes and where it lives.

**Options.**
- **A. A month calendar in the Classroom,** as suggested. The Classroom is closed, so nobody could reach it until CLS-1 opens the room, and then only by walking there. A month grid is hard to read in a panel 400 pixels wide. About two days.
- **B. A list of upcoming dates, one click from the "This week" line.** Reachable from every room. The schedule fields it needs are built by ANN-3. A few hours on top of ANN-3.
- **C. Nothing new.** The "Outline" link of ANN-3 opens the full agenda table, which holds the same dates with everything else.

**Suggested.** B. A student asking "what is due?" wants a short list, in order, wherever they are standing. A grid adds drawing work and gives no more than the list does.

**How it should behave.**
1. Clicking the "This week" line, anywhere except on one of its links, opens "Upcoming dates" over the side panel. The line shows a small arrow at its end to say it opens.
2. The list runs from today to the end of the course, grouped under week headings: "This week", "Next week", then "Week of Dec 14".
3. It holds three kinds of row, in date order: a due item, "Fri, Dec 4 · Due: HW 3", a link when it has one; a cancelled class, "Wed, Dec 2 · No class: (note)"; and a day off, "Mon, Dec 7 · No class: (note)".
4. Rows dated today are marked "today".
5. Ordinary class meetings are not listed.
6. At the bottom, "Show past dates" adds the earlier rows above, in grey. A link "Full schedule" opens the agenda reading in a new tab.
7. With nothing to list it reads "No due dates are on the schedule yet."
8. Esc or the close button closes it. Every row and link can be reached with the keyboard.

**Where in the code.** `virtual_space/client/src/main.ts`: a `renderDates` function that uses the same reply as `renderThisWeek`, and fetches it again when the list is opened. `virtual_space/client/static/index.html`: the list. No server change beyond ANN-3.

**How we check it.**
- With a test agenda that has two due items, one cancelled class and one day off after today: the list shows four rows in date order under the right week headings.
- Click a due item with a link: it opens in a new tab and the list stays open.
- Press "Show past dates": a due item from last week appears in grey.
- Open the list with the keyboard alone, move through the rows, close it with Esc.

**Not included.** A month grid. Export to a calendar app. Personal reminders. A calendar inside the Classroom: when the room opens, CLS-1 (section 08) can show this same list there.

### ANN-5. An email reminder for a message left unread for three days

**From:** PR 6.5 · **Status:** Decide (suggested: later) · **Size:** M · **Depends on:** ANN-2, OFF-4

**What changes.** Nothing this round, if the suggestion below is taken.

**Options.**
- **A. Build it now.** The site would need a mail service and its settings, a timer, a saved "last reminded" time for each student, and wording for the email.
- **B. Later.** Build the things a reminder would point at first, and count them in the bell.
- **C. Never.** Rely on the bell and on the course's existing channels.

**Suggested.** B, for four reasons.
- There is nothing to remind about yet. Nobody can leave a message in an office today. Messages to a student arrive with OFF-4 and SOC-2.
- The site sends no email. A mail service is a new outside dependency with its own account and its own failures.
- The site sleeps when nobody is connected, so no timer runs on day three. A reminder would need a scheduled job outside the site that wakes it.
- The site uses each student's sign-in address only to know who they are. Sending mail to it is a new use, and it needs a rule the class has agreed to and a way to opt out.

**What it would need later.** The bell of ANN-2 already answers "what have I not seen?" for anyone who opens the site. If messages then sit unread, add in this order: an opt-in switch in the student record, a daily job, one email at most per student per day that says only "You have unread items on the campus" with a link, and no message text in the email.

## Open questions

1. In the agenda, does the Homework cell mean "assigned at this class" or "due at this class"? The Library shows it after the word "due" today. This doc treats it as assigned, and puts due dates in the new Due column.
2. Is the file marked as the course agenda on the live site the full course outline? If not, where should the "Outline" link go?
3. On Saturday and Sunday the line switches to "Next week". Is that right, or should it stay on the week that is ending?
