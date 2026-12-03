# 11. A plain course website

Today the course information lives inside the campus: you walk your avatar into a room to see it. This section proposes a few ordinary web pages, beside the campus, that show the same schedule, readings, handouts and announcements. "Plain" means a normal page of text and links that works on a phone and with a screen reader.

## What exists now

### Everything is reached through the map

The site has one front door. The address of the site opens the campus: a tile map with a side panel. Course information shows in the side panel only while your avatar stands in the right room.

| What | Where you must stand | What you see |
|---|---|---|
| Readings | The Library | The shelf of readings. Each title opens in a new tab. |
| Schedule | The Library | The next two classes, above the shelf. The full schedule is the course outline, which sits on the shelf as one of the readings once the instructor has uploaded it. |
| Handouts | Your own office | Your list of handouts, with how many sections you have graded. |
| Announcements | Any student office | The announcements board. |
| Project repositories | The Computer Lab | A card for each repository (section 09). |

- There is no page that lists any of these. There is no menu and no site map.
- A student who is signed in but has no office starts in the hall. The hall has no board, so they see no announcements and no handout list until they walk into an office.
- When the instructor posts an announcement, everyone connected at that moment gets one chat line saying there is a new announcement on the office board. The line does not hold the announcement.

Code: `virtual_space/client/src/main.ts` (`renderBoard`, `renderShelf`, `renderUpNext`, `renderRepos`, `renderHandouts`), `virtual_space/server/rooms/MainRoom.ts` (`checkBoards`, `sendBoard`).

### The data is already served by the campus server

Each kind of information already has one source on the campus server. The campus page asks for it when you enter the room.

| What | How the campus page gets it | Function on the campus server | Where the data lives |
|---|---|---|---|
| Schedule | `GET /api/agenda` | `taAgenda()` | The TA brain reads it from the course outline. |
| Reading list | `GET /api/materials` | `taMaterials()` | The TA brain's list of readings. |
| One reading | `GET /api/materials/:id/file` | `taMaterialFile()`, `renderMarkdownPage()` | The TA brain's files. |
| Handout list | `GET /api/handouts` | `listBundles()`, `studentIndex()`, `studentHash()`, `loadStudentFile()` | Files on the campus server. |
| One handout | `GET /handout/:id` | `resolveAssignment()`, `renderHandoutPage()` | Files on the campus server. |
| Announcements | The `board` room message. There is no web route. | `getBoard()` with the `ANNOUNCEMENTS` feed | A file on the campus server, held in memory while it runs. |
| Repositories | `GET /api/repos` | `loadRepos()` | A file on the campus server. |

- A schedule row has a date, a week, a lecture number, the content, the homework and a topic. There is no separate field for a cancelled class or for a due date. Section 06 adds those.
- If the TA brain is down, the schedule and reading routes answer with an error status and an empty list. Handouts, announcements and repositories do not use the TA brain and keep working.
- The handout routes work out who you are on the server. The list holds only your own progress, and a handout page shows only the version assigned to you.

Code: `virtual_space/server/index.ts` (the routes above), `virtual_space/server/ta.ts`, `virtual_space/server/handouts.ts`, `virtual_space/server/boards.ts`, `virtual_space/server/repos.ts`, `virtual_space/server/identity.ts` (`identify`).

### Three kinds of ordinary page already exist

- A reading written in Markdown opens as a page made on the server, with math typeset.
- A handout opens as a page made on the server.
- The instructor's feedback page for a handout.

These pages are a single column of text, at most 760 px wide, with a dark background, and they take their width from the device. Not verified: how each one looks on a real phone. Each has one link at the top, "Back to the campus". Readings that are slide decks or PDF files are sent as they are, with nothing added.

So the site already knows how to make a plain page. What is missing is a set of pages that list things.

Code: `virtual_space/server/render.ts` (`renderMarkdownPage`, `BASE_CSS`, `escapeHtml`), `virtual_space/server/handout-render.ts` (`renderHandoutPage`, `renderDashboard`).

### What the campus page asks of a device

- The campus page needs a window about 920 px wide. Below that it scrolls sideways. It has no layout for small screens.
- The map is drawn on a canvas with no text alternative, and the page has no labels or live regions for a screen reader. Section 03 covers both (PAN-5, PAN-6).
- Moving needs arrow keys or a pointer. There is no list of rooms to pick from. CAM-2 in section 02 adds one.
- The page loads a script of about 1.3 MB (about 0.36 MB compressed) and then holds a live connection. The page disconnects after 15 minutes without input.

This is the strongest practical reason for a plain site. A student on a phone, or a student using a screen reader, cannot check when the homework is due.

Code: `virtual_space/client/static/index.html` (the widths of `#game-col` and `#side`), `virtual_space/client/src/main.ts`.

## What students reported

- Add a regular website beside the campus, like the Stanford course site shown in class, where students open the schedule, lecture notes, handouts and announcements directly. Both versions should show the same course information. The student also said they like walking around the campus (Site PR 1.1). Today there is no page that lists any of these.
- Put class cancellations, deadline changes and the next assignment at the top of the home page, and link to the latest lecture notes so a student can catch up after missing class (Site PR 1.3). Today there is no home page. The nearest thing is the next two classes in the Library, and the announcements board in the offices.
- A new student may see the Library without knowing they must walk inside to see the readings (Site PR 1.2). This is the same problem seen from the map. CAM-2 and OFF-1 answer it inside the campus. The plain pages answer it outside.
- The site should support phones and screen readers (PR 2.10). Section 03 owns the campus side. The plain pages give those students the course information without waiting for the map to be made accessible.

## Proposed updates

### WEB-1. Plain pages for the schedule, lecture notes, handouts and announcements

**From:** Site PR 1.1 · **Status:** Do this round · **Size:** M · **Depends on:** none

**What changes.** The campus server serves five plain pages behind the same sign-in as the campus: a home page, the schedule, the readings, your handouts and the announcements. Each page is built on the server from the same function the campus uses, so the two can never disagree. The campus stays as it is, with a link each way.

**Decision.** Build option A, the plain pages. Students can reach course information directly on phones and with a screen reader, using the same data as the campus.

**How it should behave.**

1. Five pages exist: `/home`, `/schedule`, `/readings`, `/handouts`, `/announcements`. The site root redirects to `/home`. The campus opens at `/campus`. The address shared with students on the first day is `/home`.
2. Every page works out who you are on the server, the same way the handout page does. If that fails, the page shows "Not signed in. Could not verify who you are." with status 401. On the deployed site no page takes a name, an address or a role from the link.
3. Every page has the same top: a "Skip to content" link, the course title, the line "Signed in as" with your display name, and a menu with Home, Schedule, Readings, Handouts, Announcements and "Enter Virtual Campus", which links to `/campus`. The menu marks the current page. Your email address is not shown. The schedule and readings are available to anyone signed in, including someone not on the class roster.
4. `/schedule` shows every class in date order in one table with the columns Date, Week, Topic, In class and Due. A class with nothing planned shows "not planned yet". The next class, by the "today" rule of section 06, carries the words "Next class" and can be reached at `/schedule#next`. A cancelled class shows the word "Cancelled" (the field comes from section 06). Past classes stay on the page.
5. `/readings` shows the same readings, with the same titles, order and grouping as the Library shelf (LIB-1). Each row has the title as a link to the existing reading page, the format in words ("PDF", "HTML", "Markdown"), and a link with the text "Download".
6. `/handouts` shows only your own handouts. Each row has the title as a link to the existing handout page, the chapter, and "2 of 5 sections graded" or "All 5 sections graded". A student with no office sees the titles without links and the note the campus already gives: "You are not on the class roster yet, so no version has been assigned to you. Tell the instructor." The instructor sees each handout with a "Preview" link and a "Feedback" link.
7. `/announcements` shows every announcement on the class feed, newest first, each with its text, its signature, and its date and time in the course time zone. With none it shows "No announcements yet." Each announcement has its own address on the page, `/announcements#<its id>`.
8. Announcement text is shown as typed, with the same small formatting the campus board applies (bold, inline code, links). HTML in the text is shown as text. If ANN-1 changes how announcement text looks, this page follows it.
9. A page that needs the TA brain and cannot reach it still shows its top and menu, then one line: "The schedule is unavailable right now. Reload the page to try again." or "The reading list is unavailable right now. Reload the page to try again." The status is 502. The wait is at most 10 seconds.
10. If handouts are switched off on the server, `/handouts` says "Handouts are unavailable right now." with status 503.
11. Pages use a light background and dark text. They are complete without JavaScript, use one column, fit a 320 px wide screen with no sideways scroll, and put wide tables in their own scroll box.
12. Pages work with a screen reader: one `h1` per page, headings in order, `header`, `nav` and `main` landmarks, a caption and column headers on the schedule table, link text that says where the link goes, and no meaning carried by color alone.
13. The server tells the browser not to store `/home` and `/handouts`, since they hold one student's data.
14. A link each way:
    - The header card of the campus side panel gains a link "Course pages" that opens `/home` in a new tab.
    - When the window is narrower than the campus needs, the campus page shows a line at the top: "The campus needs a wider window. The course pages work on any screen." with a link "Open the course pages". If PAN-5 gives the campus a phone layout, PAN-5 decides whether this line stays.
    - The top line of a Markdown reading page and of a handout page gains a second link, "Course pages", next to "Back to the campus".
15. A plain page is one request. It holds no live connection, takes no seat on the campus, and is not affected by the idle disconnect.
16. After sign-in, a bookmarked plain-page address opens the requested page. It does not send the student back to the home page or campus.

**Where in the code.** Everything is on the campus server. The TA brain is not changed.

- New file `virtual_space/server/site.ts`. It holds `renderSitePage(title, bodyHtml, current, who)`, which builds the shared top, menu and page frame from `BASE_CSS` and `escapeHtml` in `virtual_space/server/render.ts`, and one function for each page body. It also holds the small text formatter for announcements, a server copy of what `renderRich` does in the campus page.
- `virtual_space/server/index.ts`: five `GET` routes. Each calls `identify()` first. Move the campus entry page to `/campus` and redirect the site root to `/home`. Keep asset, API and room connection paths working at the new campus address.

| Page | Calls | Links to |
|---|---|---|
| `/schedule` | `taAgenda()`, the function behind `GET /api/agenda` | `/readings` |
| `/readings` | `taMaterials()`, the function behind `GET /api/materials` | `GET /api/materials/:id/file`, and the same with `?download=1` |
| `/handouts` | `saltGuard()`, `listBundles()`, `studentIndex()`, `studentHash()`, `loadStudentFile()` | `GET /handout/:id`, and for the instructor `GET /admin/handouts/:id` |
| `/announcements` | `getBoard(ANNOUNCEMENTS)` from `virtual_space/server/boards.ts` | none |
| `/home` | see WEB-2 | all of the above |

- The body of `GET /api/handouts` moves into one function, for example `handoutListFor(who)` in `virtual_space/server/handouts.ts`, and both the JSON route and `/handouts` call it. This is what keeps the two lists equal.
- Dates are formatted on the server in the course time zone. The "today" rule and the new schedule fields come from section 06.
- `virtual_space/server/render.ts` (`renderMarkdownPage`) and `virtual_space/server/handout-render.ts` (`renderHandoutPage`): the second link in the top line.
- `virtual_space/client/static/index.html`: the "Course pages" link in `#side-head`, and the narrow-window line, shown by a CSS width rule with no script.
- No new saved state. No new files in the data folder.
- WEB-1 can be built before LIB-1 and before the course dates of section 06. Until they exist, `/readings` lists the readings as the shelf does today, `/schedule` has no "Cancelled" mark, and "Next class" is the first class dated today or later in the course time zone.

**How we check it.**

- A new test script, `virtual_space/scripts/site-test.ts`, starts its own campus server with its own data folder and roster, as `handout-test.ts` does.
- Each of the five pages returns status 200 and HTML for a roster student. Each contains exactly one `h1`, a `nav`, a `main`, and the "Skip to content" link.
- The site root opens `/home`. Click "Enter Virtual Campus": the campus loads at `/campus`, movement and chat work, and "Course pages" opens `/home`.
- A signed-in person outside the roster can open `/schedule` and `/readings`.
- While signed out, open a bookmarked `/readings` address and sign in: `/readings` opens. Repeat with an assigned handout page and confirm that the requested handout opens.
- By hand: use only Tab, Shift+Tab and Enter to reach every course page and open a reading. Focus stays visible throughout.
- By hand: the plain pages use a light background and dark text.
- `/handouts` as student A shows A's graded count. As student B it shows B's. Neither page contains the other's count. The script runs in local test mode and picks the two students the way `handout-test.ts` does.
- `/handouts` as a signed-in person with no office shows the roster note and no handout links.
- The instructor pins an announcement in the campus. A reload of `/announcements` shows it first, with no restart. After an unpin it is gone.
- An announcement containing `<i>x</i>` shows those characters as text.
- With the TA brain stopped, `/schedule` and `/readings` return 502 with the unavailable line, and `/handouts` and `/announcements` still return 200.
- With both servers running, the titles on `/readings` equal the titles from `GET /api/materials`, in the same order, and the rows on `/schedule` equal the rows from `GET /api/agenda`.
- By hand: at 320 px wide no page scrolls sideways. With JavaScript turned off every page reads the same. With a screen reader the menu, the headings and the schedule table are announced. Text and links meet a contrast of 4.5 to 1.
- By hand: the campus shows the "Course pages" link, and at a 600 px wide window it shows the narrow-window line.

**Not included.**

- The TA. There is no chat on the plain pages in this round. See open question 2 for the option.
- The map, avatars, room chat, the Prep Room and the TA Office. Those stay in the campus.
- Marks for unread readings and unseen announcements (LIB-3, ANN-2). The plain pages show everything and mark nothing as new. Whether opening a reading from a plain page counts as opened is for LIB-3 to settle.
- Instructor actions. Posting, uploading and editing stay in the instructor's panel on the campus.
- A second copy of any data. If a later page cannot be built from an existing function, the function is added once and both views call it.

### WEB-2. A home page with this week's updates at the top

**From:** Site PR 1.3 · **Status:** Do this round · **Size:** S · **Depends on:** WEB-1, ANN-3

**What changes.** `/home` is the first plain page. It puts what changed first, then what is due next, then a link to the latest lecture notes. It reads the course dates owned by section 06 (ANN-3, ANN-4) and the class announcements feed (ANN-1). It defines no dates and no rules of its own.

**Decision.** Build option A with WEB-1. A student can check cancellations, deadlines and lecture notes from the home page.

**How it should behave.**

1. The page shows four blocks in this order, each under its own heading: "What changed", "Due next", "Latest lecture notes", "More".
2. **What changed** lists, in this order:
   - each cancelled class from today through 13 days after today, including both dates, as "No class on Wed, Dec 2."
   - each due date that the course dates mark as changed, as "Homework 3 is now due Wed, Dec 9 (was Fri, Dec 4)." This line needs section 06 to keep the earlier date. If it does not, a changed deadline shows here only through the instructor's announcement.
   - the announcements posted in the last 7 days, newest first, at most three. Each shows its date and its first 280 characters, with a link "Read the full announcement" to its place on `/announcements`.
   - If the schedule and announcements both loaded successfully and there is nothing to list: "Nothing has changed in the last week."
   - Last, a link "All announcements".
3. **Due next** lists the next three due dates that are today or later, from the course dates, as "Wed, Dec 9: Homework 3", followed by "due today", "due tomorrow" or "in 5 days". With none it shows "Nothing is due." Below is a link "Full schedule" to `/schedule#next`.
4. **Latest lecture notes** shows the topic of the week (the same text as the "This week" line of ANN-3) and a link to the deck of the most recent class held on or before today, with that class's date. Which deck belongs to which class comes from LIB-1. Until LIB-1 gives that link, the block shows only a link "All readings" to `/readings`.
5. **More** links to "Your handouts" with a count such as "3 handouts, 1 not finished", lists the project repositories with the same names, descriptions and links as the Computer Lab, and ends with "Enter Virtual Campus", linking to `/campus`.
6. "Today" follows the rule of section 06: the date in the course time zone. All dates on the page are shown in that time zone.
7. Each source can fail separately. If the schedule cannot be read, "What changed" shows "Could not check class cancellations or deadline changes." alongside any announcements that loaded. "Due next" and "Latest lecture notes" each show "The schedule is unavailable right now." If announcements cannot be read, "What changed" shows "Could not load announcements." alongside any schedule changes that loaded. Show "Nothing has changed in the last week." only when the schedule and announcements both loaded successfully. Show "Nothing is due." only when the schedule loaded successfully and has no upcoming due dates. The page status is 200.
8. The page never shows another student's data. The handout count is your own.

**Where in the code.**

- `virtual_space/server/site.ts`: `renderHome`. `virtual_space/server/index.ts`: `GET /home`, which calls `identify()`, then gathers `taAgenda()`, `getBoard(ANNOUNCEMENTS)`, `taMaterials()`, `handoutListFor(who)` and `loadRepos()` side by side, so one slow source does not hold up the rest.
- The "today" rule, "what is cancelled" and "what is due next" must be functions on the campus server, in the module section 06 adds for course dates. `/home`, `/schedule`, the "This week" line (ANN-3) and the calendar (ANN-4) all call them. Today the only code of this kind runs in the browser (`renderUpNext` in `virtual_space/client/src/main.ts`), and the server cannot call it.
- No new saved state.

**How we check it.**

- With a test schedule holding a cancelled class next week and a due date in three days, `/home` shows the "No class on" line under "What changed" and the due date under "Due next" with "in 3 days".
- Set today to a cancelled class date: the cancellation appears under "What changed". Repeat at 11 pm Central on that date: it still appears. The next day it is gone.
- The instructor pins an announcement. A reload of `/home` shows it under "What changed". With the current time set eight days later (the date functions take the time as an argument, so a test can set it), it is no longer on `/home` and is still on `/announcements`.
- With an empty schedule and no announcements, the page shows "Nothing has changed in the last week." and "Nothing is due."
- At 11 pm Central time on a class day, that class still counts as today.
- With the TA brain stopped, the page returns 200. "What changed" shows "Could not check class cancellations or deadline changes." and any loaded announcements. The two schedule blocks show the unavailable line and handouts still show. Neither "Nothing has changed in the last week." nor "Nothing is due." appears.
- Make only the announcements source fail: schedule changes still appear alongside "Could not load announcements." The page does not show "Nothing has changed in the last week."
- The "Due next" items on `/home` equal what the "This week" line (ANN-3) shows in the campus for the same day.

**Not included.** Unread counts and a notices bell (ANN-2). A calendar grid (ANN-4). A way to choose what the home page shows.

## Open questions

1. Should the plain site get an "Ask the TA" page in a later round? It would be a form that sends one question to the TA and shows the answer as a page, in the same conversation the student has in the campus. It needs TA-9 (several students at once), TA-3 (an answer as a full page) and TA-5 (history) first.
