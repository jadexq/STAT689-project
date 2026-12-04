# 04. Virtual TA

The TA is the course's AI teaching assistant. It stands in the TA Office on the map, and you talk to it through the chat box. This section covers what the TA is told, how it finds course material, how its answers look, how it names its sources, what it remembers, and how the TA Office works.

Words used in this section:

- **The brain** is the TA's own server (`virtual_ta`). It builds the prompt, calls the language model and keeps each student's conversation. A browser cannot reach it. Only the campus server can.
- **The campus server** (`virtual_space`) runs the map and the chat. It passes your message to the brain and brings the answer back.
- **A turn** is one message in your conversation with the TA: either yours or the TA's.
- **A passage** is a piece of a reading, at most 1,500 characters long. The brain cuts every reading into passages and searches them.
- **The prompt** is the text the brain sends to the model with your conversation: who the TA is, the rules it follows, and the passages it found.

## What exists now

### Where you talk to the TA

- The TA is one character that stands in the TA Office and never moves. A chat message reaches the TA only because you are standing in that room. There is no way to address the TA from another room.
- The TA Office holds one student at a time. While someone is inside, the door and every tile in the room are blocked for everyone else. A padlock is drawn on the door and added to the room sign.
- A second student gets one of two messages. Clicking into the room shows a message from the client that the office is occupied, one student at a time. Walking into the door shows a notice from the server that names the student inside and says to try again in a few minutes.
- There is no queue, no "you are next", no greeting, no example questions and no Leave button. You leave by walking out.
- After 4 minutes without a chat message in the office you get "Still there?" with the seconds left. After 5 minutes your avatar is walked back to your own office. Only sending a message resets this clock. Moving does not.
- The instructor has no avatar. The instructor's view follows the TA, so the instructor sees everything said in the TA Office as it happens. The instructor can also ask the TA questions on a private line and can speak as the TA.

Code: `virtual_space/server/map.ts` (`ROOMS`, `soloOccupancy`), `virtual_space/server/rooms/MainRoom.ts` (`blockedFor`, `shutMsg`, `checkDoors`, `sweepSoloRooms`, `handleChat`, `adminPrivateChat`, `speakAsTA`), `virtual_space/client/src/main.ts` (`refreshDoors`, the pointer handler that sends `goto`).

### One skill

A skill is one kind of job the TA can do. The code holds five: `coach`, `classroom`, `author`, `review` and `announce`. Only `coach` is live. The router returns `coach` on its first line, so the other four cannot be reached, by a chat command or in any other way. `coach` answers a question directly, using passages from the course readings, with one model call for each message.

Code: `virtual_ta/server/router.ts` (`SINGLE_SKILL`, `route`), `virtual_ta/server/skills/coach.ts` (`coach`).

### What the TA is told

- **Who it is.** A short persona text names it "the Virtual TA" for the course, sets a warm and concise voice, and says never to invent facts about the course. It does not say the TA is an AI, that it is not the instructor, or that it does not grade.
- **Announcements.** With every message the campus server sends the newest announcements: up to ten, up to 1,500 characters, each with its posting date.
- **The schedule.** One line for each planned row of the course schedule: date, weekday, week, lecture, content, homework, topic. Rows with nothing planned are only counted. The block is capped at 6,000 characters and the oldest rows are dropped first.
- **Today's date.** It appears only inside the schedule header, as "COURSE SCHEDULE (today is YYYY-MM-DD)". It is the UTC date, so in the evening in US Central time it is already the next day. Today's weekday is not given. If no schedule is loaded, the model gets no date at all.
- **Cancelled classes.** There is no idea of a cancelled class. The TA knows of one only if the schedule row or an announcement happens to say so in words.
- **Grading.** Nothing. No prompt mentions how work is graded.
- **The website.** Nothing. No prompt describes the map, the rooms, or where to find things.
- **You.** The model is not told your name. Your name is only written to the log.
- The prompt says that for dates and deadlines the announcements and schedule override anything a reading says.
- When the words of a question match no reading, the brain uses a prompt that tells the model to say the question "is not covered by the course materials". A schedule question can land there, even though the schedule sits in the same prompt.

Code: `virtual_ta/server/persona.ts` (`BASE_PERSONA`), `virtual_ta/server/skills/coach.ts` (`noticeboard`, `scheduleBlock`, `agendaLine`), `virtual_ta/server/agenda.ts` (`loadAgenda`), `virtual_space/server/rooms/MainRoom.ts` (`bulletin`).

### How the TA finds course material

- The search is by keyword. There are no embeddings.
- Markdown readings are cut at their headings first, so each passage knows the headings above it. HTML files have all tags removed, and PDF pages are merged into one text, before cutting. So a slide deck or a PDF loses its slide and page structure and becomes one long run of numbered passages.
- The search uses the words of your current message only. Earlier messages are not used. A follow-up such as "can you explain that more" has no search words and finds nothing.
- When no reading is locked, the model gets up to 12,000 characters of passages, at most 8 from one reading.
- Once a message names a reading (by its id, its title, its link, or even one distinctive word of its title), the conversation is locked to that reading. Every later question is answered from that reading alone. Naming another reading switches the lock. Nothing removes it, and it is restored after a restart.
- While a reading is locked, any message that contains a question mark is saved, without your name, to a list of questions for that reading. The brain can turn the list into a digest for the instructor.

Code: `virtual_ta/server/materials.ts` (`rawText`, `stripHtml`, `sections`, `chunkText`, `buildIndex`, `searchMaterials`, `searchWithin`, `matchReading`), `virtual_ta/server/skills/coach.ts` (`coach`, `questionDigest`), `virtual_ta/server/logger.ts` (`recordQuestion`).

### How an answer looks

- The coach prompt tells the model to keep to three or four sentences plus at most one small code snippet "unless they ask for more", with no headings, no bullet lists and no tables, at most one bold phrase, and math only inline between single dollar signs. The reply is capped at 600 tokens, or 500 when no passage matched.
- The brain rewrites `\[ ... \]` to `$$...$$` in every reply. So a display equation can still reach the chat as `$$...$$`, although the prompt asks for none.
- The campus chat renders three things: `**bold**`, `` `inline code` `` and bare `http` links. Everything else shows as typed: a fenced code block shows its backticks, `$...$` shows the dollar signs, and lists, headings and tables are plain text.
- KaTeX (the math typesetter) and the Markdown renderer run only on the campus server, for reading pages and handout pages. Neither is in the client bundle.
- A reply arrives whole. Nothing is streamed. While the TA works you see one line, "(name) is typing…", which clears when the reply arrives or after 45 seconds. The brain gives the model up to 180 seconds, and the campus server waits the same.
- A long reply is one bubble. There is no fold, no "show more" and no copy button. Every new line scrolls the log to the bottom.
- If the brain cannot be reached or returns an error, the TA says a fixed line written for developers: it says the TA brain is not reachable and names the command that starts the TA server.

Code: `virtual_ta/server/skills/coach.ts` (`CHAT_STYLE`), `virtual_ta/server/llm.ts` (`normaliseMaths`, `chatLLM`), `virtual_space/client/src/main.ts` (`addMsg`, `renderRich`, `renderTyping`), `virtual_space/server/rooms/MainRoom.ts` (`agentRespond`, `TA_OFFLINE_MSG`), `virtual_space/server/ta.ts` (`taChat`).

### Sources

- With each reply the brain returns the titles of the readings whose passages were put in the prompt, whether or not the answer used them. The campus server forwards at most three. The chat shows each as a small amber tag with a document icon and the title. The tag is plain text, not a link.
- Inside the prompt each passage is labelled with the reading's title and its heading trail. A passage with no heading is labelled `part N`, where N is its running number in that reading. That is the usual case for decks and PDFs. So "part 126" means the 126th passage of a reading. It is not a slide number or a page number, and nothing maps it to one.
- The only link the brain holds for a reading is one optional link for the whole document.

Code: `virtual_ta/server/materials.ts` (`Passage`, `passageBlock`), `virtual_ta/server/skills/coach.ts` (`coach`), `virtual_space/server/rooms/MainRoom.ts` (`agentRespond`), `virtual_space/client/src/main.ts` (`addMsg`).

### What is remembered

- The brain keeps one conversation for each student. Its key is built on the server from your sign-in, so it is the same after a reload or a restart.
- The brain keeps the last 24 turns, about 12 exchanges, and sends all of them to the model with each new message.
- Every turn is added as one line to a log file for that student: the time, the student, who spoke, the text, the skill, and the reading in focus. The sources and the passages are not logged.
- After a restart the brain rebuilds the last 24 turns from that file.
- No endpoint returns a conversation. The campus server never sends old messages to a client.
- The campus client keeps chat only in the page. After a reload the log is empty. After a reconnect without a reload, or after the idle "Rejoin" button, the old lines are still there.
- After 15 minutes without input the client disconnects and shows an overlay that says "Your conversation is saved." The brain does have it, but nothing puts it back on your screen.

Code: `virtual_ta/server/session.ts` (`ensureSession`, `hydrate`, `HISTORY_LIMIT`), `virtual_ta/server/logger.ts` (`logTurn`, `readTurns`), `virtual_space/server/rooms/MainRoom.ts` (`taWho`), `virtual_space/client/src/main.ts` (`showIdleOverlay`, `rejoinFromIdle`).

### Several students at once

- The brain can answer several students at once. It has no lock and no queue, and each conversation has its own history.
- The limits are on the campus side. The TA character has one `busy` flag. While it is set, a new student message gets no reply from the TA. The message is not queued, it is not sent to the brain, and the student is not told. It still shows in the room.
- The instructor's private line uses the same flag. While the instructor's question is being answered, a student's message in the TA Office gets no reply.
- A reply is delivered to whoever is in the room when it is ready. If the student who asked has walked out, or was sent home by the quiet rule or a dropped connection, they do not get it. A student who has come in since does.
- If the model call fails, the question stays in the brain's history with no answer after it.

Code: `virtual_space/server/rooms/MainRoom.ts` (`AgentRuntime`, `scheduleReplies`, `agentRespond`, `deliverToRoom`, `sendToRoomClients`, `onLeave`), `virtual_ta/server/index.ts` (the `/api/chat` handler).

## What students reported

- On Monday, Nov 16, a student asked "Is there class today?" and the TA said yes, because class meets Monday, Wednesday and Friday. Class had been cancelled on Canvas. The TA also mixed up how homework is graded with how the design-doc work is graded, and answered as the instructor: "I assign the final mark" (PR 2.1). The code explains all three: a cancellation exists only if someone wrote it into the schedule or an announcement, no prompt holds grading rules, and the persona never says the TA is not the instructor.
- After a reload the chat was empty, yet the TA still remembered the conversation and could refer to "the formula above" when nothing was above (PR 2.2, PR 3.1). Students ask for the recent TA turns to come back, for a "My conversations" page, and for a Markdown download that labels the student and the TA, for the TA conversation only and not room chat (PR 1.3, PR 2.2, PR 3.1). PR 3.1 says the idle disconnect and the 60 minute connection cut also wipe the screen. In the code they do not, unless the page reloads: a reconnect and the "Rejoin" button keep the lines already drawn.
- Answers arrive as raw markup: `$$\text{Attention}(Q,K,V)=...$$`, code fences and asterisks (PR 2.3, PR 3.2, Site PR 1.4). This happens because the chat renders only bold, inline code and links, while the brain itself rewrites display math to `$$...$$`. Students ask for the KaTeX and Markdown rendering the reading pages already have, with a Copy button on code.
- Three or four sentences with no lists and no display equations suits "when is HW 2 due" but not "walk me through multi-head attention" (PR 3.2). In the Library on a 1024 by 768 screen the chat is about three lines tall, so students ask for a way to open a long answer in more room (PR 2.5, PR 3.2). The size of the chat box itself is PAN-1 in section 03.
- Source tags such as "topic03b-share" are plain text. One answer cited "part 126 & 127" of a deck that has 88 slides (PR 2.4). A part number is a passage number, as described above. Students ask that each tag open the reading at the slide or passage the answer came from, scrolled to it and highlighted (PR 2.4, PR 3.3, Site PR 1.4).
- In the TA Office the door locked, the TA said nothing, and the only way out was to walk out (PR 2.8). Students waiting outside see only a padlock, and ask for a short queue until the TA can talk to several students at once (PR 2.8). They also ask to see that the office is busy before walking there (Site PR 1.4). The padlock state is sent to every client and drawn on the door, so you see it only when the door is on your screen.
- The TA should talk with several students at the same time (Instructor 3). Today it cannot: one room, one student in it, one answer in flight.
- A student typed "help" and the TA talked about the course project steps (PR 7.4). Every message is searched against the readings, and no prompt describes the website.
- The TA could keep track of the topics each student keeps asking about, so the student, the TA and the instructor can see where the difficulty is (PR 6.9). Today the brain only collects questions per reading, without names, and only while a reading is locked.
- Found while reading the code: once a reading is named, later questions about anything else are answered from that reading alone, and a follow-up with no content words finds nothing (Code reading).

## Proposed updates

### TA-1. Correct answers about dates, deadlines and grading

**From:** PR 2.1 · **Status:** Do this round · **Size:** M · **Depends on:** ANN-3

**What changes.** The brain builds a logistics block in code and puts it in every prompt: today's date and weekday, this week's classes with cancellations, what is due soon, the announcements, and a course rules text that the instructor writes. The TA must answer logistics questions from that block and quote it, or say it is not sure and link to the course outline. The persona says the TA is an AI assistant, is not the instructor, and does not grade. "The course outline" means the schedule reading in the Library.

**How it should behave.**
1. Every prompt holds these parts, in this order. Each part is always present, with "none" when empty.
   - `TODAY: Monday, November 16, 2026 (US Central time)`. The date follows the "today" rule of section 06. It is present even when no schedule is loaded.
   - `THIS WEEK`: every schedule row from Monday to Sunday of the current week, each marked `past`, `today` or `upcoming`, and marked `CANCELLED` when section 06's cancelled field is set.
   - `DUE SOON`: every due date in the next 14 days, soonest first, with its weekday.
   - `ANNOUNCEMENTS`: as today, newest first, with posting dates.
   - `COURSE RULES`: the instructor's text, whole, up to 4,000 characters.
   - `SCHEDULE`: the planned rows, as today.
2. The prompt carries this rule: "For questions about dates, whether class meets, deadlines, what is assigned, grading or course policy, answer only from the logistics block and quote the line you used. If the block does not answer the question, say you are not sure and give the link to the course outline. Never work an answer out from a pattern, such as the usual meeting days."
3. Asked "Is there class today?" on a day whose row is cancelled, the answer begins with "No" and quotes the row or the announcement.
4. Asked the same on a day with no row, the answer says the course outline lists no class today and gives the link.
5. When an announcement and the schedule disagree, the announcement wins, and the answer says what each one says.
6. Asked about grading, the answer quotes the course rules. If there is no rules text, or it does not cover the question, the answer is "I am not sure", the link to the outline, and "please ask the instructor".
7. The persona adds: "You are an AI assistant for this course. You are not the instructor and not a human teaching assistant. You do not assign, change or predict grades, and you cannot give extensions. Speak of the instructor in the third person."
8. A logistics question whose words match no reading is no longer told it "is not covered by the course materials". That prompt now says: "No reading matched. If this is a logistics question, answer it from the logistics block."
9. If the schedule cannot be loaded, the block says `SCHEDULE: not available`, and rule 2 makes the TA say it is not sure.

**Where the instructor edits the text.** The course rules are one Markdown file (grading, late work, how to submit, office hours, who to contact). The instructor uploads it with the existing "Add course material" form, ticking a new checkbox, "Course rules". Uploading again with the same id replaces it, and the next question uses the new text with no restart. Cancellations and due dates are edited in the schedule file (section 06). Announcements are pinned as today.

**Where in the code.** Brain: a new `virtual_ta/server/logistics.ts` builds the block and takes the current time as an argument, so tests can fix the date. `skills/coach.ts` (`noticeboard`, `scheduleBlock` and the three prompts) uses it. `persona.ts` (`BASE_PERSONA`) gets the new lines. `materials.ts` (`Reading`, `saveUpload`, `isPinned`) gets a `rules` flag that works like `agenda`: one file at a time, kept out of the search. `index.ts` reads `rules=1` on upload. Campus: `client/static/index.html` and `client/src/main.ts` add the checkbox to the upload form.

**How we check it.**
- A test with no model builds the block for a fixed Monday, with a schedule whose Monday row is cancelled: it contains the `TODAY` line with the weekday, and `CANCELLED` on that row.
- The same test at 11 pm Central time still names that day, not the next one.
- With the model and the same schedule: "Is there class today?" gets an answer that begins with "No". "Who decides my grade?" gets an answer that names the instructor and does not contain "I assign".
- With no rules file, "How is homework graded?" gets "I am not sure" and a link to the outline.
- Upload a changed rules file and ask again without a restart: the answer quotes the new text.

### TA-2. Math, Markdown and code render in the chat

**From:** PR 2.3, PR 3.2, Site PR 1.4 · **Status:** Do this round · **Size:** M · **Depends on:** none

**What changes.** The chat client renders the TA's messages with Markdown and KaTeX. The approach: `marked` and `katex`, the two libraries the campus server already uses for reading pages, are built into the client bundle. Nothing is loaded from another site. The KaTeX stylesheet and fonts come from the `/katex` path the campus server already serves. The two math rules now in `render.ts` move to one shared module, so the chat and the reading pages read `$...$` the same way.

**How it should behave.**
1. The new renderer applies to messages from the TA: live replies, restored history (TA-5) and the greeting (TA-7). All other chat lines keep today's renderer.
2. It renders paragraphs, bold, italics, inline code, fenced code blocks, numbered and bulleted lists, tables, block quotes, links, inline math `$...$` and display math `$$...$$`. A heading is shown as a bold line, no larger than the body text.
3. Math uses the same guard as the reading pages, so "$5 and $10" stays prose. A formula KaTeX cannot read is shown in red in its place, and the rest of the message still renders.
4. A wide equation, table or code block scrolls sideways inside its own box. A message never makes the panel wider.
5. Each fenced code block has a "Copy" button at its top right. A click copies the code, without the fence lines. The button reads "Copied" for 2 seconds. If the browser refuses, it reads "Copy failed". There is no syntax coloring.
6. Raw HTML in a message is shown as text and never becomes part of the page. A link is live only if it starts with `http://`, `https://` or `/`. Other links are shown as plain text. Links to other sites open in a new tab. Images are not loaded: an image is shown as a link with its alt text.
7. If the renderer throws on a message, that message falls back to today's renderer.
8. Replies still arrive whole and are rendered once. Streaming is not added, so a half-written formula or table never has to be drawn. What you see while waiting is the thinking state of TA-9.
9. The coach prompt's math rule changes to: inline math between single dollar signs, a display equation on its own lines between `$$`. The rewrite in `normaliseMaths` stays.

**Where in the code.** Campus: a new `virtual_space/shared/math-markdown.ts` holds `mathBlock`, `mathInline` and `tex`, moved out of `server/render.ts`, which now imports them. `client/src/main.ts` gets `renderAnswer(text)` and `addMsg` gets a `rich` option. `client/static/index.html` links `/katex/katex.min.css` and adds styles for rich bubbles, which need `white-space: normal`. Brain: `skills/coach.ts` (`CHAT_STYLE`). The minified KaTeX script is about 270 KB and `marked` about 43 KB before compression. The client bundle is about 1.3 MB today.

**How we check it.**
- Send a test reply that holds a list, a table, a fenced Python block, `$\sqrt{d_k}$`, a display equation and "it costs $5 and $10". The bubble has KaTeX elements for the two formulas, a `pre` with a Copy button, and the price sentence unchanged.
- Click Copy and paste: the clipboard holds the code only.
- A reply that contains `<script>` and a `javascript:` link shows both as plain text.
- With the panel at its normal width, the page's scroll width does not grow when the table and the display equation arrive.
- A reading page with math looks the same before and after the move to the shared module.

**Not included.** Markdown in messages typed by students or said by virtual students. Syntax coloring. Streaming.

### TA-3. A long answer opens as a full page

**From:** PR 2.5, PR 3.2 · **Status:** Do this round · **Size:** M · **Depends on:** TA-2, TA-5

**What changes.** The length rule in the coach prompt is relaxed: a short question still gets a short answer, and a request to explain something can run on and use lists and display equations. A long answer is cut in the bubble, with a link that opens the whole answer as a page rendered by the campus server.

**How it should behave.**
1. The style rule becomes: "Match the length to the question. A question with a short answer (a date, a definition, yes or no) gets one to three sentences. A request to explain, derive, compare or walk through gets short paragraphs, a list where there are steps, and display equations where they help, in about 400 words at most. Go longer only when the student asks."
2. The reply cap rises from 600 to 1,500 tokens. The prompt used when no passage matched gets the same style rule and the same cap.
3. If the model stops because it reached the cap, the brain adds a last line: "This answer was cut short. Ask me to continue."
4. In the chat, a TA bubble whose rendered body is taller than 360 px is cut at 320 px with a fade. Under it are two controls: "Show more" and "Open full answer".
5. "Show more" opens the bubble in place and becomes "Show less". The log does not jump to the bottom when you use it.
6. "Open full answer" opens `/ta/answer/<turn id>` in a new tab. The page shows the date and time in US Central time, "You asked:" with your question, then the answer with full-size headings, lists, tables, display equations and code blocks with Copy buttons, then the sources as links (TA-4). The top of the page links back to the campus and to "My conversations" (TA-6).
7. A bubble at or under 360 px has neither control.
8. Only the student who asked can open the page. Any other id, or another student's id, gives a 404 page: "No such answer."
9. If the brain cannot be reached, the page says: "This answer is unavailable right now. Try again in a minute."

**Where in the code.** Brain: `skills/coach.ts` (`CHAT_STYLE`, the three `maxTokens`), `llm.ts` (return whether the model stopped at the cap), `index.ts` (the `/api/chat` reply gains `turnId`). Campus: `server/ta.ts` (`TaChatResult.turnId`), `server/rooms/MainRoom.ts` (the `chat` message carries `turnId`), `server/index.ts` (new route `GET /ta/answer/:id`, which calls `identify()` and reads the student's own turns through TA-5), `server/render.ts` (a strict mode in which raw HTML in the source is shown as text, and a `renderAnswerPage` built on `renderMarkdownPage`; TA answers always use the strict mode), `client/src/main.ts` (`addMsg`).

**How we check it.**
- "When is the next class?" gets at most three sentences.
- "Walk me through multi-head attention step by step" gets an answer with a list or a display equation, and its bubble is cut with both controls.
- "Open full answer" shows the same text, uncut, with the question above it.
- The same address opened by a second student gives the 404 page.
- A reply forced to stop at the cap ends with the "cut short" line.

**Not included.** A wider or taller chat box (PAN-1). Editing or sharing an answer page.

### TA-4. Citations link to the exact slide or passage

**From:** PR 2.4, PR 3.3, Site PR 1.4 · **Status:** Do this round · **Size:** L · **Depends on:** LIB-2

**What changes.** When the brain cuts a reading into passages, it keeps for each passage an anchor (the address of a place inside the reading, defined by LIB-2 in section 05) and a label a person can read: "slide 23", "section: Attention", "page 4". Each reply carries the list of passages that were given to the model. Each source chip in the chat becomes a link that opens the reading at that place.

**How it should behave.**
1. The brain stores an anchor and a label with every passage:
   - **HTML deck.** The file is split at its `section.slide` elements before the tags are removed. A passage never crosses a slide. The Nth slide gives anchor `slide-N` and label "slide N". The slide's first heading counts as the passage's heading in the search.
   - **Markdown.** The anchor is `sec-<slug>` of the nearest heading above the passage, with the slug rule of LIB-2. The label is "section: " and that heading. Text before the first heading has no anchor.
   - **PDF.** Text is taken page by page instead of merged. A passage never crosses a page. Page N gives anchor `page=N` and label "page N".
   - **Anything else** (plain text, an HTML file with no `section.slide`): no anchor and no label.
2. In the prompt each passage is numbered and labelled: `[2] from "nanoGPT", slide 23`. The words "part N" are gone from the prompt, so the model can no longer quote a passage number.
3. The prompt asks the model to name the label in its sentence ("slide 23 of nanoGPT") and to put the passage number in square brackets after it.
4. The reply carries `sources`: one entry for each passage given to the model, with its number, reading id, title, anchor, label, and `cited`, which is true when that number appears in the answer.
5. The chat shows up to six chips: cited passages first, then the best matches. If the model cited nothing, the top three passages are shown. A chip reads "[2] nanoGPT · slide 23", or "[2] nanoGPT" when there is no label. Keep a separate chip for each cited number, even at the same anchor. Group only uncited matches by reading and anchor. If there are more than six, a last chip reads "+N more" and opens the rest.
6. An uncited chip is a link to `/api/materials/<id>/file#<anchor>` and opens in a new tab. With no anchor it opens the reading at the top.
7. For each cited number, save the passage text and a hash of the reading file used to index it. Show the numbered text under "View cited passage" beside the chip. The chip opens a saved citation in a new tab, identified by the TA turn id and passage number.
   - If the file has changed or is missing, show the saved excerpt and "Reading changed or unavailable." Skip the old anchor.
   - For an unchanged HTML deck or Markdown reading, use the LIB-2 anchor. Within that slide or section, match the saved passage against the visible text, treating runs of whitespace as one space. If it matches exactly once, scroll to the match and highlight it for a few seconds.
   - With zero or multiple matches, keep the LIB-2 jump and show the numbered excerpt above the reading. With no anchor, show the excerpt and a link to the top of the reading. For a PDF, show the excerpt and a link to the cited page.
8. When a whole short reading was given to the model instead of passages, there is one chip with the title and no anchor.
9. The sources are saved with the TA's turn in the log, so restored history (TA-5), the answer page (TA-3) and "My conversations" (TA-6) show the same links.

**What cannot be done.**
- **PDF.** The link can open a page, not a passage, and nothing is highlighted. The jump is done by the browser's own PDF viewer. Not verified: that every common browser honors `#page=N`. A scanned PDF with no text gives no passages at all.
- **Decks without marked slides.** Not verified: that every course deck marks its slides with `section.slide`. A deck that does not is treated as plain text, and its chips open the top of the deck.

**Where in the code.** Brain: `materials.ts` (`rawText` returns units with an anchor and a label instead of one string; `Passage` gains `anchor` and `label`; `buildIndex`, `passageBlock`), a small `anchors.ts` holding the slug rule, `skills/coach.ts` (prompt wording, the `sources` list), `logger.ts` (`logTurn` saves `sources`). Campus: `server/rooms/MainRoom.ts` (forward all `sources` for "+N more"), `client/src/main.ts` (`addMsg` draws link chips). The campus server serves `/ta/answer/<turn id>/source/<number>` with the same access rules as TA-3. The LIB-2 reading script matches and highlights the passage.

**How we check it.**
- Index a test deck of five `section.slide` elements: every passage has an anchor from `slide-1` to `slide-5`, and none holds text from two slides.
- Index a three-page test PDF: labels are "page 1" to "page 3".
- The slug test cases of LIB-2 give the same anchors in the brain as on the reading page.
- Ask a question answered on slide 3 of the test deck: a chip reads "slide 3", and clicking it opens the deck at that slide.
- Cite two different passages under one heading. Before and after reload, each number opens and highlights its own passage.
- Repeat one passage twice in the section, then test a passage with no visible match. In both cases the excerpt appears and neither passage is highlighted.
- Replace a deck with reordered slides. An old citation shows the saved text and the warning without jumping to a slide.
- No reply and no chip contains the word "part" followed by a number.

**Not included.** Identifying which sentence within a cited passage the model used. Anchors for plain text files.

### TA-5. Chat history comes back after a reload

**From:** PR 1.3, PR 2.2, PR 3.1 · **Status:** Do this round · **Size:** M · **Depends on:** TA-2

**What changes.** The brain gets an endpoint that returns one student's turns from the log. Only the campus server can call it, and the campus server fills in whose turns to fetch from the sign-in. When you join, the campus server sends your recent TA turns to your client, and the client draws them again. This covers your own conversation with the TA only. Room chat is not saved and is not restored.

**How it should behave.**
1. On every fresh join the campus server sends your last 24 turns with the TA to your client only. That is the same number the TA itself keeps, so what you see is what the TA still has in mind.
2. The client draws them at the top of the chat log under a divider, "Earlier with the TA". Each turn shows its date and time. TA turns use the TA-2 renderer, the TA-3 cut and the TA-4 chips. A second divider, "Now", follows.
3. Above the first restored turn is a link, "See all earlier messages", which opens "My conversations" (TA-6).
4. The log is scrolled to the bottom after drawing.
5. Nothing is drawn twice. Every turn has an id, and the client skips ids it has already drawn. This matters when a reconnect falls back to a fresh join without a reload.
6. A question the TA failed to answer is shown with a grey note: "No answer: the TA was unavailable."
7. If the history cannot be fetched within 5 seconds, joining is not held up. The log shows one line: "Your earlier TA conversation could not be loaded." with a "Retry" link.
8. A student with no turns sees no dividers.
9. The idle overlay text changes from "Your conversation is saved." to: "Your conversation with the TA is saved and comes back when you rejoin. Room chat is not saved."
10. The instructor's private line with the TA is restored the same way, for the instructor only.

**Where in the code.** Brain: `logger.ts` (every logged line gains an `id`; `readTurns` accepts a `before` id; a line logged before this change gets an id made from its time stamp), `index.ts` (new `GET /api/history` with `sessionId`, `limit` and `before`, returning `{ turns, more }`, and only lines whose own `sessionId` field equals the one asked for). Campus: `server/ta.ts` (`taHistory`), `server/rooms/MainRoom.ts` (in `onJoin`, after `init`, send a new message `taHistory { turns }`; the conversation key comes from the same helper as `taWho`), `client/src/main.ts` (`wireRoom` handles `taHistory`; `showIdleOverlay` gets the new text).

**How we check it.**
- Ask two questions, reload: both questions and both answers are back, with times, under "Earlier with the TA".
- Wait for the idle overlay and press Rejoin: no turn appears twice.
- As a second student, join: none of the first student's turns appear.
- Stop the brain and reload: the campus loads, and the "could not be loaded" line shows. Start the brain and press Retry: the turns appear.
- The overlay shows the new sentence.

**Not included.** Restoring room chat. Deleting history.

### TA-6. A "My conversations" page with Markdown export

**From:** PR 1.3, PR 2.2, PR 3.1 · **Status:** Do this round · **Size:** M · **Depends on:** TA-5

**What changes.** A page on the campus server lists your whole conversation with the TA, grouped by day, and offers it as a Markdown file. It reads the same history endpoint as TA-5.

**How it should behave.**
1. `/my/conversations` shows your TA turns grouped by day in US Central time, newest day first. Inside a day the turns run oldest first.
2. Each day has a heading such as "Monday, November 16, 2026". Each turn shows who spoke ("You" or "Virtual TA") and the time. TA answers are rendered as on the answer page (TA-3), with source links (TA-4).
3. The page shows the newest 200 turns. A link at the bottom, "Show older", loads the 200 before them.
4. A button at the top, "Download as Markdown", saves `ta-conversation-<today's date>.md` with every turn, not only those on the page. Each day heading also has a "Download this day" link.
5. The file starts with a title line that holds your display name and the export date. Then, for each day, a `##` heading with the date, and for each turn a bold speaker label with the time (your display name, or "Virtual TA"), the text as it was written, and a "Sources:" line when there are any. In both downloads, each numbered citation is a Markdown link to its saved TA-4 citation, with the full site URL so it works from a local file. Maths stays as `$...$`, so the file renders in any Markdown viewer that supports math.
6. The page and the file hold only your own conversation with the TA. They hold no room chat and no other student's turns.
7. With no turns the page says: "You have not talked to the TA yet."
8. If the brain cannot be reached the page says: "Your conversations could not be loaded right now. Try again in a minute."
9. The campus panel has a "My conversations" link that opens the page in a new tab. Where the link sits is decided in section 03.

**Where in the code.** Campus: `server/index.ts` (new routes `GET /my/conversations` and `GET /my/conversations.md`, with `?before=` and `?day=`; both call `identify()` and build the conversation key on the server), `server/render.ts` (a page template beside `renderAnswerPage`), `server/ta.ts` (`taHistory`), `client/static/index.html` and `client/src/main.ts` (the link).

**How we check it.**
- After a few questions on two different days, the page shows two day groups in the right order.
- The downloaded file opens in a Markdown viewer with both speakers labelled and the formulas intact.
- Open both exports from disk while signed in. Each numbered link opens the same citation as in chat.
- "Download this day" holds only that day's turns.
- A second student's page shows none of the first student's turns.

**Not included.** An instructor view of students' conversations. Search inside the page. Defer deletion this round to focus on restoring and exporting history.

The next three updates belong together. TA-9 is the main design, so it comes first. TA-8 is needed only under one of its options. TA-7 sits on top of both.

### TA-9. The TA talks with several students at once, and no message is dropped

**From:** Instructor 3 · **Status:** Do this round · **Size:** L · **Depends on:** none

**What changes.** Every student gets a private conversation with the TA. Several answers can be on their way at once. A reply goes only to the student who asked, wherever they are standing when it is ready. A message sent while the TA is still answering you waits in line behind your own pending answer instead of being lost. While you wait, you see that the TA is thinking. What the TA Office becomes is a choice, given under Options.

**How it should behave.**
1. A message to the TA, and the TA's reply, are shown to you only. Other students do not see them. The instructor's view keeps showing them, as it does today, each with the student's name (see Open questions).
2. The single `busy` flag no longer applies to the TA. The campus server keeps a line for each student. One question per student is with the model at a time. Later questions wait in the order sent.
3. Up to three of your questions can wait. A fourth is refused with the notice "The TA still has 3 of your questions waiting. Send this one after an answer arrives." The text is put back in the input box.
4. Across the class, up to five questions are with the model at once. Beyond five, questions start in the order they arrived, and no student gets a second turn while another student is still waiting for a first.
5. From the moment your question is accepted until its answer or its failure arrives, a status line under the chat log reads "The TA is thinking…". After 10 seconds it adds the time waited, for example "The TA is thinking… 25 s". With more questions waiting it adds "1 more of your questions is waiting." While you wait for one of the five places it reads "The TA is helping other students. Your question is in line." The input box stays usable.
6. The reply is sent to the student who asked, in whatever room their avatar is in. If they are no longer connected, nothing is sent. The answer is already in the log and comes back with the history at their next join (TA-5).
7. If you reconnect while an answer is pending, the status line comes back, because the line is kept under your student key and not under the connection.
8. If the brain fails or 180 seconds pass, you get: "The TA could not answer this question: (the first 80 characters of it). Try again." "Try again" sends the same question again. The developer wording shown today is removed. Your next waiting question then starts.
9. A failed question is marked failed in the brain's log and is left out of what the model sees, so a retry does not put the question in the history twice.
10. The instructor's private line is one more conversation with its own line. The "one moment" reply goes away.
11. Virtual students are unchanged. They keep their own `busy` flags.

**Options for the TA Office.**
- **A. It stays a private room for one student at a time, and students can also reach the TA from other rooms.** This keeps the one-on-one feel. It needs a new control by the chat box to choose between "this room" and "the TA", and it needs the queue of TA-8 for the room itself. The room's lock then has little purpose, since nobody has to enter to ask.
- **B. It holds several students at once, each with a private thread.** In the TA Office everything you type goes to the TA and only you see it. There is no door lock, no padlock, no "occupied" message and no queue. You still walk in to talk to the TA, as today. This is the smallest change: the rule "the room you stand in decides who hears you" stays, and the panel needs no new control.
- **C. B, and the TA can also be reached from any room.** The most convenient, and the largest: B plus the control from A. It can be added after B without undoing anything.

**Suggested.** B. It gives the instructor's request in full, removes the lock and the dropped messages, and makes TA-8 unnecessary. C can follow once section 03 has settled the chat box (PAN-1, PAN-2).

**How option B should behave.**
1. The TA Office loses the one-at-a-time rule. Any number of students can stand in it. Avatars do not block each other today, so no movement rule changes.
2. In the TA Office, every chat message you send goes to the TA. There is no room chat there. The room line by the chat box (PAN-2) reads "Talking to: the TA (private)".
3. Outside the TA Office, chat is room chat as today and does not reach the TA.
4. The 4 and 5 minute quiet rule of the TA Office is removed. The general rule stays: after 10 minutes without moving or chatting you are walked back to your office.
5. When the instructor speaks as the TA, the line goes to every student standing in the TA Office. It is the one TA line that is not private, and it is marked "to everyone here".

**Where in the code.** Campus: a new `server/taQueue.ts` holds the lines for each student and the limit of five. `server/rooms/MainRoom.ts`: `handleChat` sends a message from the TA Office to the queue instead of the room; `scheduleReplies` and `agentRespond` no longer handle the TA; `adminPrivateChat` uses the queue; `TA_OFFLINE_MSG` is removed; delivery goes to the asker's client and to instructors. New messages to the client: `taStatus { state, waiting, since }` and `taFailed { text }`. `server/map.ts`: the TA Office drops `soloOccupancy` and gains a flag that marks it as the TA's room. `client/src/main.ts`: `wireRoom` handles the two new messages, and the status line replaces the typing line for the TA. Brain: `index.ts` runs the turns of one conversation one after another, as a second guard, and marks a failed question in the log; `logger.ts` (`readTurns`) skips questions marked failed.

**How we check it.**
- Two students in the TA Office ask at the same moment. Each sees "The TA is thinking…", each gets their own answer, and neither sees the other's question or answer.
- One student sends three questions in a row: three answers arrive, in order.
- A student asks, then walks to the Library before the answer: the answer arrives in the Library.
- A student asks, then closes the tab. On the next join the answer is in the restored history.
- With the brain stopped, a question gets the "could not answer" line with "Try again". After the brain starts, "Try again" gets an answer, and the brain's history holds the question once.
- A script with six students and a stand-in brain that waits 5 seconds: never more than five calls at once, and all six get answers.

**Not included.** Group conversations with the TA. The TA speaking first, other than the greeting of TA-7. Option C.

### TA-8. See that the TA Office is busy before walking there, and wait in a queue

**From:** PR 2.8, Site PR 1.4 · **Status:** Decide (suggested: only if the office stays one at a time) · **Size:** M · **Depends on:** TA-9, CAM-2

**What changes.** If the TA Office keeps its one-student rule, students need to see that it is taken before they walk over, and need a fair way to wait. PR 2.8 asked for this "until the TA can talk to several students at once".

**Options.**
- **A. Build it.** Needed if TA-9 keeps the office one at a time (option A there). It costs a waiting list on the server and three small pieces of interface.
- **B. Do not build it.** Right if TA-9 follows option B or C. The office is then never full, so there is nothing to show and nothing to wait for.

**Suggested.** B, because this draft suggests option B in TA-9. If the review of TA-9 keeps the one-student room, build A as follows.

**How option A should behave.**
1. The "TA Office" entry in the "Go to" menu (CAM-2) reads "TA Office (busy, 2 waiting)" while the office is taken. The padlock on the door stays.
2. A student who clicks the office, walks into its door, or picks it in the menu while it is taken gets one message, the same in all three cases: "The TA is with another student." with the buttons "Join the queue" and "Not now". The message does not name the student inside.
3. In the queue you see "You are 2nd in line for the TA Office." and a "Leave the queue" button. The number updates as the line moves.
4. When the office frees, the first student in line gets "The TA Office is free." with a "Go now" button, and the door is held for them for 60 seconds. "Go now" walks them in. If they do not press it in time, they leave the line and the next student is offered the office.
5. You leave the line by pressing the button, by disconnecting, or by entering the office.
6. The line is kept in memory. A restart empties it.

**Where in the code.** Campus: `server/rooms/MainRoom.ts` (an ordered list of student keys beside `soloRooms`; `blockedFor` lets the held student through; one message text in place of the two used today; new messages `taQueue { position, length }` and `taFree`), `client/src/main.ts` (the three pieces of interface, and the removal of the client's own "occupied" text).

**How we check it.** With three students: the second and third join the line and see "1st" and "2nd". When the first leaves the office, the second is offered it and the third sees "1st". If the second does nothing for 60 seconds, the third is offered it.

### TA-7. The TA greets you in the TA Office, and there is a Leave button

**From:** PR 2.8 · **Status:** Do this round · **Size:** S · **Depends on:** TA-9, ANN-3

**What changes.** When you walk into the TA Office the TA says hello, says what it can help with, and offers two or three example questions drawn from this week's schedule. A Leave button walks you out.

**How it should behave.**
1. On entering the TA Office you get one line from the TA, sent to you only: "Hi (your first name). I am the course's AI assistant. Ask me about the readings, the schedule, or how this website works. This conversation is private to you. The instructor can read it. Try one of these:"
2. Under it are two or three example questions as buttons, filled in from this week's schedule row:
   - "Give me a short overview of (topic of the week)."
   - "Which reading covers (content of the next class)?", shown when the next class has content written.
   - "What is due this week?"
3. With no topic for the week, the first becomes "What can you help me with?" and the second is left out.
4. The greeting is built from fixed text and the schedule. No model call is made, so it appears at once and cannot fail. If the schedule cannot be read, the questions of point 3 are used.
5. Clicking an example puts its text in the input box and places the cursor there. Nothing is sent until you press Enter or Send.
6. You are not greeted again if you were greeted in the last 30 minutes.
7. The greeting is not part of the saved conversation. It is not sent to the brain and does not come back with the history.
8. While you are in the TA Office, a "Leave" button shows by the chat box. A click walks your avatar out through the door to the hall. The button can be reached by keyboard (PAN-6).
9. If an answer is still pending when you leave, it reaches you in the hall (TA-9).

**Where in the code.** Campus: `server/rooms/MainRoom.ts` (when a student's room changes to the TA Office, build the greeting from the schedule, which the campus server can already fetch from the brain with `taAgenda` in `server/ta.ts`, and send it with the examples in a new message `taGreeting { text, examples }`), `client/src/main.ts` (draw the greeting and the example buttons; the Leave button sends the existing `goto` message with the hall tile outside the TA Office door, which the client knows from `init`), `client/static/index.html`.

**How we check it.**
- Walk in during a week with a topic: the greeting shows at once with three examples that name the topic and the next class.
- Click an example: the text is in the input box and nothing has been sent.
- Walk out and back in within 30 minutes: no second greeting.
- Press Leave: the avatar ends in the hall, and the room line no longer says the TA Office.
- Reload: the greeting is not in the restored history.

**Not included.** Examples written by the model. A greeting in other rooms.

### TA-10. The TA can explain how to use the website

**From:** PR 7.4 · **Status:** Do this round · **Size:** S · **Depends on:** CAM-1

**What changes.** The TA is given a short text on how the website works. The text is written once, in one file, and the welcome guide of CAM-1 (section 02) shows the first part of the same file, so the guide and the TA cannot disagree.

**How it should behave.**
1. One Markdown file holds the site guide, in two parts. "Welcome" is what CAM-1 shows on the first visit. "Reference" adds the rest: how to move, what each room is for, which rooms are closed and why, who a chat message reaches, how to reach the TA, where readings, handouts and announcements are, the idle rules, and what is saved.
2. The file is at most 3,000 characters. A longer file is cut at 3,000 and the server logs a warning at start.
3. The campus server reads the file at start, adds one line for each room from the room list (its name, and its purpose or its closed note, as CAM-1 and CAM-5 define them), and sends the result to the brain with each chat request, the same way it sends the announcements. The brain puts it in the prompt under "HOW THE WEBSITE WORKS".
4. The prompt carries this rule: "If the student asks how to use the website (moving, rooms, chat, where things are), answer from HOW THE WEBSITE WORKS and not from the readings. If the answer is not there, say so and point to the Help button."
5. The single word "help", with or without a slash or a question mark, gets a fixed reply with no model call: "I can help with two things. The course: ask about a reading, a concept, the schedule or a deadline. The website: ask how to move, where a room is, or where to find readings and handouts. The Help button opens the full guide."
6. Any update in this doc that changes how the website works also changes this file. The file is part of what "done" means for that update.

**Where in the code.** Campus: a new `virtual_space/server/site-guide.md`, read at start, `server/ta.ts` (`taChat` sends `siteGuide`), and a small route or build step so the CAM-1 guide shows the "Welcome" part. Brain: `index.ts` (accept `siteGuide`, as it accepts `bulletin`), `session.ts`, `skills/coach.ts` (the new block, the rule, and the fixed reply to "help").

**How we check it.**
- "help" gets the fixed reply at once.
- "How do I get to the Library?" gets an answer that matches the file and cites no reading.
- "Why is the Classroom closed?" gets the reason the file gives.
- Change a sentence in the "Welcome" part and restart: both the welcome guide and the TA's answer change.

### TA-11. Keep track of the topics each student finds hard

**From:** PR 6.9 · **Status:** Decide (suggested: later) · **Size:** L · **Depends on:** TA-4, TA-5

**What changes.** The TA would keep, for each student, a running note of the topics they ask about again and again. The student would see their own list, the TA would use it to explain differently, and the instructor would see which topics the whole class finds hard.

**Options.**
- **A. Later.** Build nothing now. Costs nothing. TA-4 and TA-5 lay the ground in the meantime.
- **B. Class-level only, now.** Count questions by reading and section across the class, with no names, and show the instructor a weekly list. Small, and close to the question digest the brain already collects. It gives students nothing directly.
- **C. The full version.** Per-student notes, a page for the student, and a view for the instructor. Large, and it stores a judgment about each student.

**Suggested.** A, later. It waits on one decision that is not about code: who may see what. Does the instructor see each student's list, or only class totals? Does a student agree to it, and can they clear their list? Until that is answered there is nothing safe to build. It would then need: a small file of topic counts per student, a rule that turns a question into a topic, a page for the student, and a class summary for the instructor. TA-4 makes the second item cheap, because every answer will record which reading and section its passages came from. No extra model call is needed to count them.

### TA-12. Follow-up questions search every reading, not only the last one named

**From:** Code reading · **Status:** Decide (suggested: do) · **Size:** M · **Depends on:** none

**What changes.** Naming a reading no longer locks the conversation to it. It changes the same functions as TA-4, so the two are best built together. Every question searches all readings. A named reading is preferred, not exclusive. A short follow-up borrows search words from your previous question.

**Options.**
- **A. Keep the lock and add a way out.** A phrase such as "search all readings", or a button, clears it. Cheap. The default stays wrong: a student who does not know about the lock still gets answers from one reading.
- **B. Remove the lock.** Every message searches everything, a named reading gets a boost, and a short follow-up reuses the previous question's words. About a day of work. No extra model call.
- **C. Have the model rewrite each follow-up into a full question before the search.** Best at vague follow-ups. It adds one model call, and its wait, to every message.

**Suggested.** B. It removes the trap without making every answer slower. C can be tried later if follow-ups still miss.

**How option B should behave.**
1. Every message is searched against all readings.
2. If a message names a reading by its id, its full title or its link, that reading's passages count double in the ranking for that message, and it may supply more than 8 passages. Other readings can still appear.
3. One word of a title no longer selects a reading. It is an ordinary search word.
4. If a message has fewer than three search words after common words are removed, the search adds the words of your previous question, and keeps the boost of a reading you named in it.
5. If a reading is named in the message and its whole text fits in the prompt, the whole text is given, as today, for that message only.
6. When nothing matches, the prompt says: "No passage matched this message. If it follows up on your previous answer, continue from the conversation. Otherwise say it is not covered by the course materials and answer from general knowledge."
7. A saved lock from an old conversation is ignored when a conversation is rebuilt from the log.
8. A question is added to the question list of the reading that supplied the top passage, so collecting questions no longer depends on a lock.

**Where in the code.** Brain: `skills/coach.ts` (`coach` loses the branch on `session.readingId`), `materials.ts` (`searchMaterials` takes an optional preferred reading and extra words; `matchReading` drops the one-word fallback), `session.ts` (`readingId` gives way to the last named reading and the last question's search words; `hydrate` stops restoring a lock).

**How we check it.** In the brain's test script, with no model:
- Name reading A, then ask about something only reading B covers: the passages include B.
- Ask about attention, then "can you explain that more": the passages come from the same reading as the first question.
- A message that shares one word with a title, and is about something else, gets passages from the right reading.
- A conversation rebuilt from a log that holds an old lock searches all readings.

## Open questions

1. What should the TA Office become: a private room for one student (A), a room for several students with private threads (B), or B plus asking from any room (C)? This draft suggests B. See TA-9.
2. Once students' TA conversations are private from each other, should the instructor keep seeing all of them live, as today? If yes, is the sentence "The instructor can read it" in the greeting the right way to say so?
3. Who writes the course rules text for TA-1, and should the "course outline" link open the schedule reading in the Library or the plain schedule page of WEB-1?
4. How many questions may be with the model at once? This draft says five. Not verified: which model service the deployed site uses, and its limits.
5. (For the instructor) Is 1,500 tokens for one answer acceptable for cost? It is two and a half times today's cap.
