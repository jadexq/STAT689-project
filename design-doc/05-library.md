# 05. Library

The Library is the room that holds the course readings: lecture decks, notes and the course agenda. Walk in and the side panel shows a shelf of readings and the Library board, where the instructor pins notes. Each reading opens as a page in a new browser tab.

## What exists now

### The shelf

- When you enter the Library, the panel shows "📚 Course material" with one card per reading. A card has the title (a link), a small pill with the file format such as "HTML" or "PDF", and a "↓" link that downloads the instructor's original file.
- The list is the TA brain's list of readings. The campus server asks the brain for it and passes it on. The same list is what the TA searches when it answers, so a reading added to the shelf is also known to the TA.
- The order is the order the brain returns: uploaded readings first, in the order they were last uploaded, then the cached project README files, then the readings shipped with the code. The client does not sort.
- There is no grouping, no search, no "new" mark, and nothing records what you have opened.
- The list sits in a box 190 pixels tall and scrolls. About four cards show at a time.
- Above the list are up to two "up next" rows from the course schedule. They belong to section 06.
- The first time the shelf loads it reads "Fetching the reading list…". An empty list reads "No readings posted yet."
- When the TA brain is down, the campus server answers with an error status and an empty list. The client does not look at the status, so you see "No readings posted yet." and not an error. PAN-3 (section 03) fixes this message.

Code: `virtual_space/client/src/main.ts` (`renderShelf`, `renderUpNext`), `virtual_space/client/static/index.html` (`#shelf`), `virtual_space/server/index.ts` (route `GET /api/materials`), `virtual_space/server/ta.ts` (`taMaterials`), `virtual_ta/server/index.ts` (route `GET /api/materials`), `virtual_ta/server/materials.ts` (`listReadings`).

### Titles and the manifest

- Each folder of readings in the TA brain has a `manifest.json`, a list of entries. An entry has `id`, `title`, `file`, and optionally `link`, `pinned` and `agenda`. There is no field for a topic, a week or an order.
- The instructor adds a reading in the instructor's panel, under "📚 Add course material": a file picker, a title box with the placeholder "Title students will see", a checkbox "this is the course agenda", and Upload.
- The id is made from the file name: lower case, with every run of other characters turned into a hyphen. The instructor does not type it.
- If the title box is left empty, the client sends the file name without its extension as the title. If the brain still receives an empty title, it uses the id. So a deck uploaded from a file named `topic03b-share.html` with no title typed shows on the shelf as "topic03b-share".
- Uploading a file whose id already exists replaces the file and the whole entry, title included.
- There is no way to change a title without uploading the file again. There is no route to remove a reading, on either server.

Code: `virtual_space/client/src/main.ts` (the `up-send` click handler), `virtual_space/server/index.ts` (route `POST /api/materials`), `virtual_space/server/ta.ts` (`taUpload`), `virtual_ta/server/materials.ts` (`Reading`, `saveUpload`, `manifestAt`).

### Reading pages

- Clicking a title opens `/api/materials/(id)/file` in a new tab. The campus tab stays open.
- A Markdown reading is turned into a page on the campus server: headings, lists, tables, code, and math set with KaTeX. The page has a link back to the campus and a link to download the file. Headings have no ids, so there is no address for a place inside the page.
- An HTML reading and a PDF are passed through unchanged. The browser shows them as the file is.
- The course decks are single HTML files. A deck is a list of `<section class="slide">` elements inside one `.deck` element, and it opens as one long page that scrolls. Slides have no ids, and no deck reads a slide number from the URL. Many decks have a Lecture view, switched on by a button, the L key, or `#lecture` on the address. It hides the pages marked as reference pages and renumbers the page numbers printed on the slides.
- The route serves the same page to everyone and does not work out which student is asking, so nothing records that you opened a reading.

Code: `virtual_space/server/index.ts` (route `GET /api/materials/:id/file`, `downloadName`), `virtual_space/server/render.ts` (`renderMarkdownPage`, `renderMathMarkdown`), `virtual_ta/server/index.ts` (route `GET /api/materials/:id/file`).

### The Library board

- Under the shelf is "📌 Library board": the instructor's pinned posts, newest first, each with the text, the instructor's name and the time. An empty board reads "Nothing pinned yet."
- Only the instructor can post, from the instructor's panel. The text is pinned word for word. The TA does not write posts.
- When the instructor pins to the Library board, the TA says one line in the Library chat about the new note. Students in other rooms are not told.
- A board keeps the newest 50 posts. The instructor can unpin a post. There is no edit.
- Students cannot post to any board, and cannot reply to a post.
- The TA brain still has the code of an "announce" skill that drafted a short post from a link or an instruction. It cannot be reached today: the brain sends every message to its one answering skill.

Code: `virtual_space/server/boards.ts` (`postToBoard`, `removeFromBoard`, `getBoard`), `virtual_space/server/rooms/MainRoom.ts` (`handleAdmin`, `sendBoard`, `sendFeedToViewers`), `virtual_space/server/map.ts` (`POST_TARGETS`, `boardFeedOf`), `virtual_space/client/src/main.ts` (`renderBoard`), `virtual_ta/server/skills/announce.ts` (`announce`), `virtual_ta/server/router.ts` (`SINGLE_SKILL`).

## What students reported

- The shelf shows file names such as `topic03b-share` where a student expected a title such as "nanoGPT". There is no grouping and no hint of what is current. (PR 2.6) The shelf shows the manifest title. The title is the file name whenever the title box was left empty at upload. Not verified: that this is what happened for the decks on the live site, since this doc did not read the deployed manifest.
- On a 1024 by 768 screen the reading list shows only 4 of 17 readings. (PR 2.5) This is the 190 pixel box. PAN-1 (section 03) removes the fixed height. Grouping in LIB-1 shortens the list.
- Long decks need a jump-to-section menu. (PR 2.6) One deck in the course material has 88 slides and several have more than 100.
- A student wants to see which readings they have not opened yet: unread ones first with a "new" mark, and a count like "2 of 5 readings opened". (PR 5.2)
- AI moves fast and is hard to keep up with. A short weekly newsletter on the Library board could round up the most important papers, tools and news. (PR 6.3)
- Students could post their doubts and questions in the Library and classmates could reply, like a small class forum, so nobody stays stuck alone. (PR 6.4) Today chat reaches only the people in the same room at the same moment, and nothing a student writes is kept for classmates.

## Proposed updates

### LIB-1. Real titles, grouped by topic, with this week's deck marked

**From:** PR 2.6 · **Status:** Do this round · **Size:** M · **Depends on:** ANN-3

**What changes.** A reading gets a real title even when the instructor types none. Each manifest entry gains a topic and an order, and the shelf groups readings by topic. The readings for the current week carry a "This week" mark, decided from the course schedule that section 06 owns.

**How it should behave.**

*Titles.*
1. The upload box sends the title box as typed. When it is empty, the brain picks the title in this order: the title the reading already has, if this id was uploaded before; the text of the `<title>` element of an HTML file; the first level 1 heading of a Markdown file; the file name without its extension.
2. Uploading a file again with the topic and order boxes empty keeps the topic and order the reading already has.
3. The instructor's panel lists the uploaded readings under the upload box. Each row has boxes for title, topic and order and a Save button, so a title can be fixed without sending a 25 MB deck again. Save answers "Saved." or the reason it failed.

*Topics.*
4. A manifest entry gains two optional fields: `topic`, a short text of at most 40 characters, and `order`, a number.
5. The value of `topic` is the same code the agenda uses in its Topic column, for example `3b`, or a name such as `Attention`. The upload box gains a "Topic" box that offers the topics already in use, and an "Order" box.
6. The shelf shows one group per topic, each under a heading. A topic that is a number with an optional letter (`3`, `3a`, `3b`) goes in the group "Topic 3". Any other topic is its own group, named as typed. Readings with no topic go in a last group, "Other".
7. Numbered groups come first, by number. Named groups follow, A to Z. "Other" is last.
8. Inside a group, readings are sorted by `order` when it is set, then by topic code, then by title.
9. Each group heading shows a count, for example "Topic 3 (3)", and folds its group when clicked.

*This week.*
10. The schedule reply gives the topics of the current week and the label to use, "This week" or "Next week" (section 06, "Course dates"). A reading is marked when its topic equals one of those topics, or when a schedule topic is a bare number and the reading's topic has that number. So a schedule topic `5` marks `5a` to `5e`.
11. A marked reading shows a pill with the label next to its format pill. Groups that hold a marked reading are listed first and are open. The other groups start folded. When nothing is marked, every group starts open.
12. If the schedule cannot be loaded, the shelf still shows, grouped, with no marks.

**Where in the code.**
- TA brain, `virtual_ta/server/materials.ts`: `Reading` gains `topic` and `order`; `saveUpload` takes them, keeps the old values when the new ones are empty, and finds a default title in the file; a new function `updateReadingMeta(id, { title, topic, order })` rewrites one entry of the upload manifest. It refuses a reading that lives in another folder with "This reading was not uploaded here, so it cannot be edited."
- TA brain, `virtual_ta/server/index.ts`: `GET /api/materials` also returns `topic` and `order`; `POST /api/materials` reads the two new query fields; a new route `POST /api/materials/:id/meta`.
- Campus server, `virtual_space/server/ta.ts`: `TaReading` gains the fields; a new `taUpdateMeta`. `virtual_space/server/index.ts`: a new route `POST /api/materials/:id/meta`, instructor only, with the same check as the upload route.
- Client, `virtual_space/client/src/main.ts`: `renderShelf` groups, sorts, folds and marks; the upload handler sends `topic` and `order` and no longer fills in the file name as the title. `virtual_space/client/static/index.html`: the new boxes, the list of readings in the instructor's panel, styles for group headings and pills.

**How we check it.**
- Upload an HTML deck with the title box empty: the shelf shows the text of the file's `<title>`, not the file name.
- Upload the same file again with every box empty: title, topic and order are unchanged.
- Change a title with Save in the admin list, walk into the Library as a student: the new title shows.
- With readings of topics `3a`, `3b`, `5a` and none: the shelf shows "Topic 3 (2)", "Topic 5 (1)", "Other (1)" in that order.
- With a schedule whose current week has topic `3b`: only the `3b` reading has the "This week" pill, "Topic 3" is first and open, the other groups are folded.
- Stop the TA brain's agenda route in a test: the shelf shows its groups with no pill.

**Not included.** Search. Removing a reading (see the open questions). Names for numbered groups, such as "Topic 3: GPT from scratch".

### LIB-2. A jump-to-section menu inside long decks

**From:** PR 2.6 · **Status:** Decide (suggested: do, with TA-4) · **Size:** M · **Depends on:** none

**What changes.** Every place inside a reading gets a stable address, and the reading page gets a "Sections" menu that jumps to them. This section owns the addresses. TA-4 (section 04) uses them so a citation opens the reading at the right slide or passage.

**Options.**
- **A. Addresses and a menu, for all three formats.** About a day. Students can jump around a 100 slide deck, and TA-4 has something to link to.
- **B. Addresses only.** A few hours. TA-4 works, but a student opening a deck from the shelf gets no menu.
- **C. Nothing on the site.** The instructor adds a contents slide to each deck by hand. No code, but TA-4 cannot link to a slide, and every deck has to be edited.

**Suggested.** A. The addresses have to be built for TA-4 anyway, and the menu is a small step on top of them.

**How it should behave.**

*The three addresses.*
1. HTML deck: `#slide-N` is the Nth `section.slide` element in the file, counting from 1. Every slide counts, including reference pages that the deck's Lecture view hides. N matches the page number printed on the slide when Lecture view is off.
2. Markdown: `#sec-<slug>` is a heading. The slug is made from the heading's source text, the part after the `#` marks: lower case; every run of characters other than `a` to `z` and `0` to `9` becomes one hyphen; hyphens at the ends are dropped; the result is cut at 60 characters; an empty result becomes `section`. The second heading with the same slug gets `-2`, the third `-3`, counting in document order over all heading levels.
3. PDF: `#page=N`. The file is passed through as today, and the browser's own PDF viewer reads the address. Not verified: that every browser's viewer does. Chrome and Firefox do.

Examples of rule 2: "## 5. Tooling" gives `#sec-5-tooling`. "### What attention *actually* computes" gives `#sec-what-attention-actually-computes`. A second "## Summary" gives `#sec-summary-2`.

*Decks.*
4. When the server sends an HTML reading as a page, it adds one script tag just before the closing `</body>` tag. Nothing else in the file is changed. A download gets the original file with no script.
5. The script numbers the slides. A slide with no id gets the id `slide-N`.
6. On load, and whenever the address changes, the script reads `#slide-N`, scrolls that slide to the top of the window, and outlines it for two seconds. An N that is not a number or is out of range does nothing.
7. If slide N is hidden, the script scrolls to the next slide that shows and displays for five seconds: "Slide N is hidden in the current view of this deck."
8. The script adds a "Sections" button, fixed at the top right. It opens a list of the deck's part dividers, each with its heading and slide number. The course decks mark dividers with the class `slide--section`. A deck with fewer than two dividers lists every slide that has a heading.
9. Clicking an entry jumps to the slide, closes the list, and puts `#slide-N` in the address bar, so the link can be copied. Esc closes the list.
10. The button is hidden when printing and while the deck is in its presenting mode.
11. An HTML reading with no `section.slide` elements gets no button and no addresses. It shows as it does today.

*Markdown pages.*
12. Every heading on a rendered Markdown page has the id from rule 2.
13. The same "Sections" button lists the level 2 and level 3 headings, with level 3 indented. A page with fewer than three such headings has no button.

**Where in the code.**
- Campus server, `virtual_space/server/render.ts`: a heading renderer for `marked` that writes the id, and an exported `headingSlug` function; `renderMarkdownPage` links the script.
- Campus server, `virtual_space/server/index.ts`, route `GET /api/materials/:id/file`: for a `text/html` reading that is not a download, insert the script tag before the last `</body>` in the bytes, or at the end when there is none.
- A new static file, `virtual_space/client/static/reading-nav.js`, used by both kinds of page. It carries its own styles. It is not part of the campus bundle.
- The TA brain is not changed here. TA-4 computes the same slug in `virtual_ta/server/materials.ts` from the heading text it already keeps for each passage, so the slug rule above is the contract between the two servers. Both sides test against the three examples.

**How we check it.**
- Open a deck reading with `#slide-23` on the end of the address: the 23rd slide is at the top of the window, outlined.
- Open the menu on that deck: it lists the part dividers. Click the third: the address ends in the slide number shown beside it.
- Open a Markdown reading with `#sec-` and a heading's slug: the page opens at that heading.
- Download the deck from the shelf and search the file for `reading-nav`: nothing is found.
- A unit test runs `headingSlug` on the three examples.
- Open a PDF reading with `#page=3` in Chrome: page 3 shows.

**Not included.** Highlighting the exact sentence a TA answer used (TA-4). A menu for PDFs: the browser's viewer has its own.

### LIB-3. Mark the readings you have not opened

**From:** PR 5.2 · **Status:** Do this round · **Size:** M · **Depends on:** BASE-1

**What changes.** The site remembers which readings you have opened. The shelf lists the ones you have not opened first, marks them "new", and shows a count.

**How it should behave.**
1. A reading is "opened" when the campus server sends you its page or its download while you are signed in. It does not matter how you got there: the shelf, a link in a TA answer, or a saved link.
2. The opened readings are saved in the student record (BASE-1), in the field `readingsOpened`, a list of reading ids. A reading is added once and never removed.
3. Above the shelf, one line reads "2 of 5 readings opened". The total is every reading on the shelf. Ids in the record that are no longer on the shelf are not counted.
4. A reading you have not opened shows a "new" pill.
5. Inside each topic group (LIB-1), unopened readings come first. Each half keeps the order of LIB-1. Without LIB-1 the same rule applies to the whole list.
6. A folded group shows how many of its readings are new, for example "Topic 3 (3, 1 new)".
7. When you open a reading in a new tab and come back to the campus tab, the pill is gone and the count has gone up, with no reload.
8. The instructor has no student record. The instructor's shelf shows no count and no pills, and the instructor's opens are not recorded.
9. If the server cannot tell who is asking, it still sends the reading and records nothing. If saving the record fails, the reading still opens.

**Where in the code.**
- Campus server, `virtual_space/server/index.ts`, route `GET /api/materials/:id/file`: call `identify`, and after the reading is found, add its id to the student's record through the record module of BASE-1.
- BASE-1 has to offer two things this update needs: a server function that changes a record from an HTTP route, and a push of the changed record to that student's open connection, so rule 7 works. A small event emitter shared by `index.ts` and `virtual_space/server/rooms/MainRoom.ts` is enough.
- Client, `virtual_space/client/src/main.ts`: `renderShelf` reads `readingsOpened` from the record, draws the count line and the pills, sorts, and draws again when a record update arrives.

**How we check it.**
- A new student enters the Library with five readings: the line reads "0 of 5 readings opened" and all five are marked.
- Open one reading and return to the campus tab: "1 of 5 readings opened", that reading has no pill and sits below the unopened ones in its group.
- Reload the page, and restart the server: the count is still 1.
- A second student sees "0 of 5".
- Download a reading with the "↓" link: it counts as opened.

**Not included.** How far you read, or how long. A way to mark a reading unread again.

### LIB-4. A weekly AI newsletter on the Library board

**From:** PR 6.3 · **Status:** Do this round · **Size:** M · **Depends on:** ANN-1

**What changes.** A short note on what is new in AI appears on the Library board each week. The question is who writes it.

**Options.**
- **A. The TA writes and posts it by itself.** The TA searches the web each week, picks the news, writes the note and pins it. It needs web search from the TA brain, a timer on a site that sleeps when nobody is connected, a model call nobody reads before students do, and a way to stop a wrong claim going out under the course's name. Several days of work, and the result is the least checked.
- **B. The instructor picks the links, the TA drafts, the instructor edits and pins.** The brain already has most of the drafting code in its unused announce skill. About a day. Every note is read by the instructor before students see it.
- **C. The instructor writes it by hand.** No code. This works today with the Pin box.

**Chosen.** B. The TA cannot search the web today, so A would need a new search tool and a timer that wakes a sleeping site, while B reuses the link reading the brain already has. It gives students the weekly note, keeps the instructor's judgment on what matters, and costs the instructor a few minutes. The site does no web crawling of its own.

**How it should behave.**
1. The "Pin to a board" box in the instructor's panel gains a button, "Draft from links".
2. The instructor pastes one to five links into the text box, one per line, with an optional line of their own, picks the Library board, and presses the button.
3. While the draft is being written the button is disabled and the status line reads "Drafting. This can take up to a minute." The campus server gives up after 90 seconds.
4. The draft replaces the text in the box. It has one short item per link: a title, one or two sentences on what it is, one sentence on why it matters for this course, and the link. The whole draft is at most 200 words. The model is told to use only what the fetched pages say.
5. A link that could not be read is listed above the draft: "Could not read: (link)". The draft covers the others.
6. If the draft fails, the status line reads "Could not write a draft. Your links are still in the box." The text box is not changed.
7. Nothing is pinned until the instructor presses Pin. The instructor can change every word first.
8. The title box (added by ANN-1) is filled with "AI this week: (date)", for example "AI this week: Dec 4". The post is signed with the instructor's name, as every post is.
9. Students see the note on the Library board. The TA's one line in the Library chat stays as it is today.
10. There is no timer. A week with no note is a week the instructor skipped.

**Where in the code.**
- TA brain, `virtual_ta/server/skills/announce.ts`: move the fetching of a link and the writing of the prompt into functions that take several links. `virtual_ta/server/index.ts`: a new route `POST /api/draft-post` with `{ links, note }` that returns `{ text, unread }`. It does not go through the chat route, so `SINGLE_SKILL` in `virtual_ta/server/router.ts` stays as it is.
- Campus server, `virtual_space/server/ta.ts`: `taDraftPost`, with the 90 second limit. `virtual_space/server/rooms/MainRoom.ts`, `handleAdmin`: a new action `draft` that answers with a new message `adminDraft`.
- Client, `virtual_space/client/src/main.ts` and `index.html`: the button and its states.

**How we check it.**
- As the instructor, paste two links and press "Draft from links": within 90 seconds the box holds a draft with two items, each ending in its link. The Library board has not changed.
- Edit a word, press Pin, enter the Library as a student: the post shows the edited text and the title.
- Use one link that does not exist: the line "Could not read:" names it, and the draft covers the other link.
- Stop the TA brain and press the button: the failure line shows and the links are still in the box.
- As a student, send the `draft` action from a test script: it is refused.

**Not included.** Web search, a schedule, or posting without the instructor.

### LIB-5. A student discussion board

**From:** PR 6.4 · **Status:** Do this round · **Size:** M · **Depends on:** BASE-1, ANN-2

**What changes.** The Library gets a class question board. A student posts a question, classmates and the instructor reply, and everything is kept. It is the first place on the site where students write to each other outside live chat.

**Options.**
- **A. A question board in the Library.** About a day. Questions with replies, signed with display names, saved to a file.
- **B. Wait for group chats** (SOC-1, section 10). SOC-1 is large and this draft suggests leaving it for later, so students would have nothing this round.
- **C. Use a forum outside the site** and pin a link on the Library board. No code. Students leave the campus and sign in somewhere else, and the TA and the bell know nothing about it.

**Chosen.** A. It is small and it answers "nobody has to stay stuck alone". It is also the suggested first step toward SOC-1: if the class uses the board, group chats can reuse the same saved posts and rules.

**How it should behave.**
1. In the Library, under the Library board, the panel shows "Class questions": a text box with the placeholder "Ask the class a question", a counter such as "0 / 1000", an "Ask" button, and the questions, newest first.
2. Under the box one line reads: "Everyone in the class can read this, with your name."
3. A question shows its text, the author's display name, the date, and "N replies". Clicking it opens its replies, oldest first, and a reply box.
4. A question or a reply is 1 to 1000 characters. The box stops accepting text at 1000 characters and the counter turns red, so nothing is cut without the student seeing it. The server also trims it and cuts it at 1000.
5. The server signs every post with the display name it holds for the sender. The browser never sends a name. The instructor's posts are signed with the name and "Instructor", as board posts are.
6. A student must be standing in the Library to post or reply. Any signed-in student can do so. The instructor has no avatar, so the instructor reads, replies and removes from the instructor's panel, where the questions are listed with the other boards.
7. A student can post or reply once every 30 seconds. A post sent sooner is refused.
8. When a post is accepted the box clears, and everyone in the Library sees it without reloading. When it is refused the text stays in the box and a line under it gives the reason: "Walk into the Library to post.", "A post cannot be empty." or "Wait a moment before posting again." If the server does not answer within 10 seconds, the text stays in the box and the line reads "Could not send. Check your connection."
9. Posts are shown as text, with the small formatting the boards already have: bold, inline code, and links that open in a new tab. HTML in a post is shown as text.
10. Your own posts have a "Remove" link. The instructor sees "Remove" on every post. Removing a question removes its replies. If the question has replies, "Remove" first asks "This also removes N replies. Remove?" and nothing happens on Cancel. Everyone in the Library sees it go.
11. The board keeps every question. The panel shows the newest 50, with a "Show older questions" button that loads 50 more. A question takes up to 50 replies. At 50 the reply box is replaced by "This question is full. Ask a new one."
12. A reply to your question adds one to the bell (ANN-2), with the entry "New reply to your question: (first words)". It stops counting when you open the question. How many replies you have seen on each of your questions is saved in the student record (BASE-1), field `repliesSeen`.
13. If a question has no reply 3 days after it was posted, the TA posts one reply from the course readings. The site sleeps when nobody is connected, so the check runs when the server starts and once an hour while it is awake. The reply is signed "TA" and ends with "Written by the TA. It can be wrong." The TA replies at most once to a question, never to a removed question, and never posts a question of its own. Its reply adds one to the asker's bell, like any reply.

**Where in the code.**
- Campus server, a new file `virtual_space/server/forum.ts`. Posts are saved as one line each in `forum.jsonl` in the data directory: `{ op: "post" or "reply" or "remove", feed, id, parent, by, author, text, ts }`. The file is only added to, and it is read back in order at start. `author` is the student key of BASE-1. It is never sent to a browser: each post goes out with `mine: true` or `false` for the person receiving it.
- `virtual_space/server/rooms/MainRoom.ts`: three new room messages, `forumPost { feed, text }`, `forumReply { feed, parent, text }` and `forumRemove { feed, id }`, each answered by `forumAck { ok, note }`. The handlers check the sender's room with `roomAt`, the length and the 30 second rule, and that a remover is the author or the instructor. The list goes out with the `board` message for the Library and again after each change.
- The 3-day check is in `forum.ts`. It asks the TA brain through `virtual_space/server/ta.ts` and saves the answer as a `reply` line with `by: "TA"`.
- Every line and message carries a `feed`. This update accepts one feed, `library`. RMS-1 (section 09) plans notes in the Prep Room: it can add its feed here and use these messages without replies, so student posting is built once.
- Client, `virtual_space/client/src/main.ts` and `index.html`: the list, the two boxes, the Remove links, and the same list with reply boxes in the instructor's panel.

**How we check it.**
- A test script joins as two students, both in the Library. A posts a question: B receives it. B replies: A receives it and the question reads "1 reply".
- A third student in the hall sends `forumPost`: it is refused with "Walk into the Library to post."
- B sends `forumRemove` for A's question: refused. A removes it: both see it go. The instructor can remove any post.
- Restart the server: the questions and replies are still there.
- A posts twice within 30 seconds: the second is refused.
- A posts `<b>hi</b>`: B's screen shows those characters as text.
- A leaves the Library, B replies to A's question: A's bell count goes up by one, and goes back down when A opens the question.
- A pastes 1200 characters: the box holds 1000 and the counter is red.
- A removes a question with two replies: the confirm line names 2 replies. On Cancel nothing changes.
- With 60 questions saved, the panel shows 50. "Show older questions" shows the other 10.
- A has the campus open in two tabs: a new post shows in both, and a post from the second tab within 30 seconds is refused.
- A question with no reply, with the clock moved 3 days ahead: the TA posts exactly one reply, signed "TA". Restart the server: there is still one. A question with a student reply gets no TA reply.

**Not included.** Private messages, group chats (SOC-1), anonymous posts, votes, attachments, editing a post, and any TA post other than the one in step 13.

## Open questions

1. Inside a topic group, should unopened readings move to the top (as LIB-3 says, following PR 5.2), or should decks always stay in lecture order and only carry the "new" mark?
2. Should the instructor be able to remove a reading from the instructor's panel? Today a reading uploaded under a wrong file name stays on the shelf, and in the TA's answers, for good.
3. Is "Topic 3" enough as a group heading, or should each group have a name, such as "Topic 3: GPT from scratch"? Names would need one more small list for the instructor to keep.
4. A slide address counts every slide, so it matches the page number students see only when the deck's Lecture view is off. Is that acceptable, or should links open the deck with Lecture view off every time?
