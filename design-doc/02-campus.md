# 02. Campus

The campus is the map you see when you open the website. Every student has an avatar on it and an office of their own. You walk between rooms, and the side panel shows what the room you are in offers. This section covers the map, moving around, finding rooms, the first visit, the virtual students and how avatars look.

The side panel and the chat box belong to section 03. The TA and the TA Office belong to section 04.

## What exists now

In screen text quoted below, a long dash in the code is written as a hyphen, and an emoji is named in square brackets.

### The map

- The map is a grid of 43 by 21 tiles, each 32 pixels wide. The server builds it from a list of rooms when it starts and sends it to the browser. The browser only draws it.
- Top band: ten student offices side by side. Each is 3 tiles wide and 6 tiles tall, with one door in its bottom wall.
- Middle band: one hall, named the Common Area.
- Bottom band, left to right: Classroom, Prep Room, Library, Computer Lab, TA Office. The Library, the Computer Lab and the TA Office each have one door, in the wall they share with the hall. The Classroom and the Prep Room have no door.
- A student who holds an office starts there on every visit. A signed-in person with no office starts in the hall.
- Furniture is decoration. It does not block walking and cannot be clicked.

Code: `virtual_space/server/map.ts` (`ROOMS`, `DOORS`, `MAP`, `roomAt`); `virtual_space/server/roster.ts` (`homeRoomFor`); `virtual_space/client/src/main.ts` (`WorldScene.drawWorld`, `WorldScene.drawFurniture`).

### Moving

- **Keys.** The arrow keys or W, A, S, D move one tile, and repeat every 140 milliseconds while held. There is no diagonal move. The keys work only while the cursor is not in a text field.
- **Click.** Clicking a floor tile sends that tile to the server. The server finds the shortest path and walks your avatar along it, one tile every 130 milliseconds. A new click or a key press replaces the walk.
- **A click on a wall, or on a tile no path leads to,** does nothing and says nothing.
- **A click inside a closed room, or inside the TA Office while a student is in it,** is not sent to the server. The browser adds one grey system line to the chat instead.
- **Walking into the TA Office door with the keys while the office is taken** gets a system line from the server. Its wording differs from the line a click gets. Section 04 covers the TA Office.
- **Walking into the wall of a closed room with the keys** does nothing and says nothing.
- After 10 minutes without moving or chatting outside your own office, the server walks your avatar home. Section 03 covers the idle rules.
- Nothing in the map column can be reached with the Tab key. There is no menu, no list of rooms and no shortcut to a room.

Code: `virtual_space/client/src/main.ts` (`WorldScene.update` for keys, the `pointerdown` handler in `WorldScene.create` for clicks); `virtual_space/server/rooms/MainRoom.ts` (`handleStep`, `handleGoto`, `walk`, `blockedFor`, `shutMsg`); `virtual_space/server/map.ts` (`findPath`, `walkable`).

### Looking around

- The view is zoomed in by a fixed factor of 1.5 and follows your avatar. On a laptop it shows only part of the map. From most offices the TA Office is outside the view. (Computed from the page layout, not measured on a screen.)
- Scrolling with the wheel or two fingers moves the view. Your next move brings it back to your avatar.
- The minimap is a small copy of the whole campus in the top right corner, 180 pixels wide. Avatars show as colored squares. Yours is larger and has a dark outline. An orange rectangle shows what the main view covers.
- Clicking or dragging inside the minimap moves the view. It never moves your avatar.
- The minimap has no room names.

Code: `virtual_space/client/src/main.ts` (`WorldScene.create`, `drawMiniMarkers`, `panToMinimapPoint`, `refollow`, `MINI_W`).

### Signs and name labels

- Each room has a sign drawn on its floor, centered, about 22 pixels below the top edge of the room. It is the room's name in capitals.
- The Library and Computer Lab signs start with a [pin]. An office sign shows only the occupant's name, or a placeholder such as "STUDENT 7" for an office nobody holds. The two closed rooms end with a [construction sign]. The TA Office sign gets a [padlock] in front while a student is inside.
- Each avatar carries a name label 22 pixels above its center: white text on a dark box.
- Avatars are drawn above signs. An avatar in the top row of a room covers the sign with its body. An avatar in the second row covers it with its label.
- In the Library, the Computer Lab and the TA Office, the door is in the top wall, right above the sign. Everyone who walks in crosses the sign. (Positions computed from the drawing code, not measured on a screen.)
- A label is usually wider than a tile, so the labels of avatars on neighboring tiles overlap. Nothing moves them apart.

Code: `virtual_space/client/src/main.ts` (`labelTextFor`, `labelFor`, the sign loop in `WorldScene.create`, `refreshDoors`, `updateEntities`).

### Avatars

- Every avatar is the same shape: a square 22 pixels wide with a dark outline and a soft shadow. There is no picture and no facing direction.
- Every person is the same blue. The server sets that one color for all of them. In the main view your own avatar looks exactly like a classmate's. Only the minimap marks which one is yours.
- The TA is a purple square labeled "TA [robot]".
- A virtual student is a square in its own color, labeled with its name and a [robot].
- So two things tell an AI from a person: the color, and a small emoji at the end of the label.
- A person's avatar is on the map while that person is connected, and for two minutes after a dropped connection. It does nothing by itself.
- There is no way to choose or change how your avatar looks.

Code: `virtual_space/server/rooms/MainRoom.ts` (`onJoin`, `Entity`, `broadcastWorld`); `virtual_space/server/agents.ts` (`AGENTS`); `virtual_space/client/src/main.ts` (`updateEntities`, `labelFor`).

### Virtual students

- A virtual student is an AI that stands in an office nobody holds. Five of the ten offices have a character written for them: Sam, Ben, Chloe, Dev and Grace. A character appears only while its office has not been given to a real student. The list is fixed when the server starts.
- Not verified: how many virtual students are on the live site. It depends on the roster the server was started with. If students hold all five of those offices, there are none.
- A virtual student stands on the middle tile of its office. It never moves and never speaks first.
- When a person sends a chat message in that office, the virtual student replies. The campus server writes a prompt from the character's description, a few style rules, the room name, who is in the room and the last 16 chat lines of that room, and calls the model. The TA brain is not involved.
- While the model works you see "(name) is typing". The call gives up after 90 seconds. On failure the virtual student says "(sorry - I couldn't reach my language model just now)".
- Walking into the office or standing next to the virtual student gets no reaction. Clicking it only walks your avatar onto its tile.

Code: `virtual_space/server/roster.ts` (`SLOTS`, `standInSlots`); `virtual_space/server/agents.ts` (`AGENTS`, `agentReply`); `virtual_space/server/rooms/MainRoom.ts` (`scheduleReplies`, `agentRespond`); `virtual_space/server/llm.ts` (`chatLLM`).

### Closed rooms

- The Classroom and the Prep Room each have a switch in the map file. Both are off. While a switch is off, the room has no door, carries a `closed` mark, and has a [construction sign] in its name.
- You see the room, its furniture, its sign and an unbroken wall.
- Clicking inside shows one line in the chat: "Classroom [construction sign] is under construction - you can't go in yet."
- The hint text under the map says the two rooms are closed.
- No reason is shown, and no date or condition for opening. Comments in the code give reasons: the Classroom waits for the TA's classroom skill to be reworked, and the Prep Room lost its purpose when the TA stopped leaving its office. Students never see these.

Code: `virtual_space/server/map.ts` (`CLASSROOM_OPEN`, `PREP_ROOM_OPEN`, `ROOMS`, `DOORS`); `virtual_space/client/src/main.ts` (the `pointerdown` handler in `WorldScene.create`); `virtual_space/client/static/index.html` (`#game-hint`).

### The first visit

- There is no welcome, no tutorial and no Help button.
- The only guidance is one paragraph of about 600 characters, in small grey text under the map. It is always shown. It covers the keys, clicking, the minimap, who the chat reaches, how to reach the TA, what the offices, the Library and the Computer Lab hold, and that two rooms are closed.
- The first line in the chat names your office and tells you to walk out through the door.
- Nothing remembers that you have visited before. The site saves nothing about what a student has seen.

Code: `virtual_space/client/static/index.html` (`#game-hint`); `virtual_space/client/src/main.ts` (the `init` handler in `wireRoom`).

## What students reported

- A new student sees a map and a chat box and may not know what to do first or where the TA is. The only instructions are in small text at the bottom of the screen. Students ask for a short welcome guide on the first visit that explains the keys, the minimap, the rooms and how to reach the TA, and a Help button to reopen it. (PR 1.1, PR 7.1)
- A student saw "blue circles in the offices" and could not tell whether they were students. Nothing happened on walking up to them. The student asks for name labels and a greeting on entering their room. (PR 7.2) The code draws squares, and every avatar already has a name label. Blue is the color of signed-in classmates. Virtual students have other colors and a [robot] after the name. So the blue shapes were most likely classmates at their desks, and a classmate's avatar does nothing unless that person types. Not verified: which avatars the student saw. A virtual student would not have reacted either, because it never speaks first.
- The Classroom and the Prep Room look closed with no reason, so students may think something is broken. (PR 7.3) The reasons exist only as comments in the code.
- "Clicking it from far away did not work for me, and walking tile by tile is slow." The student asks for a "Go to TA Office" button. (PR 7.6) The code has three cases where a click toward the TA Office leads to no walk: a click on a wall is silent, a click while the office is taken adds one line to the chat, and a click on the minimap moves only the view. From most offices the TA Office is outside the main view, so the minimap is the natural place to click. Not verified: which case this student hit.
- A "Go to" menu (Library, Computer Lab, TA Office, my office) would help students on trackpads, on small screens or with assistive technology. (PR 5.5) Today nothing in the map column can be reached without a mouse or the movement keys.
- A new student may see the Library without knowing they must walk inside to see the readings. The student asks for a small menu beside the map with links such as "Find lecture notes" and "Open my handouts". (Site PR 1.2) The reading list appears only while your avatar is in the Library, and the handout list only in your own office.
- "My name label covered the TA OFFICE sign." (PR 2.9) The sign is drawn under the avatars, on the floor just inside the door, so anyone who steps in covers it.
- Avatars "all feel a bit generic". Students ask to pick a look, a bitmoji-style avatar or an uploaded photo, so the space feels personal and classmates can recognize each other. (PR 6.6) All people share one color and one shape.

## Proposed updates

Three updates add a button to the same place: a short row at the top left of the map, called the **map buttons** below. They are "Go to" (CAM-2), "Help" (CAM-1) and "My avatar" (CAM-7). CAM-3 adds a one-line **map message** at the bottom of the map. CAM-5 uses it too. All of these are ordinary page elements placed over the map, not part of the drawn map, so the keyboard and a screen reader can reach them.

### CAM-1. A welcome guide on the first visit, and a Help button

**From:** PR 1.1, PR 7.1 · **Status:** Do this round · **Size:** S · **Depends on:** BASE-1

**What changes.** The first time you open the campus, a short guide appears over the map. A Help button reopens it at any time. The long hint paragraph under the map becomes one line.

**How it should behave.**
1. When the map has loaded and your student record has no `guideSeen` value, the guide opens by itself.
2. The guide is a box centered over the map, at most 520 pixels wide. If it is taller than the map it scrolls inside. Its title is "Welcome to the campus".
3. It has five short parts, in this order:
   - **Move.** "Use the arrow keys or W, A, S, D. Or click a floor tile and your avatar walks there. The Go to button walks you to any room."
   - **Look around.** "The small map in the corner shows the whole campus. Clicking it moves the view, not your avatar."
   - **Rooms.** One line for each room, in the form "(room name): (purpose)". A closed room shows its closed note (CAM-5).
   - **Talk.** "The chat reaches everyone in the same room as you. To ask the TA, go to the TA Office and type in the chat."
   - **Who is who.** Three small drawings with captions: you, a classmate, an AI character (CAM-4).
4. Two buttons sit at the bottom: "Got it" and "Take me to the TA Office". The second closes the guide and does what the TA Office row of the "Go to" menu does (CAM-2).
5. Closing the guide, by either button, the Escape key or the close mark, saves `guideSeen` in the student record (BASE-1). The value is the guide's version number, starting at 1. After that the guide does not open by itself again, on any device.
6. If the instructor raises the version number in the code, the guide opens by itself once more for everyone.
7. If the save fails, the guide still closes. It may open again on the next visit.
8. The Help button is in the map buttons. Pressing `?` while the cursor is not in a text field does the same. Both open the same guide.
9. While the guide is open, the movement keys do not move the avatar. The keyboard starts on "Got it", Tab stays inside the box, and after closing, the keyboard is back on the Help button. The box is marked as a dialog for screen readers (PAN-6).
10. The hint under the map becomes one line: "Arrow keys or W, A, S, D to move, or click a tile. G: Go to. ?: Help."
11. A signed-in person with no student record sees the guide on every visit. The instructor never gets the guide by itself, but the Help button works, so the instructor can read what students see.
12. The purpose of each room is written in one place, a new `purpose` text on each room in the map file. The guide and the "Go to" menu both read it. Starting texts:

| Room | Purpose |
|---|---|
| An office | announcements and handouts (shown only for your own office; another office shows its label alone) |
| TA Office | ask the TA |
| Library | course readings |
| Computer Lab | project repositories |
| Common Area | the hall |

**Where in the code.**
- `virtual_space/server/map.ts`: add `purpose` to `RoomDef` and to the entries of `ROOMS`. The room list already goes to the browser whole, in `init`.
- `virtual_space/client/static/index.html`: the guide box and its styles, the map buttons row (`#map-tools`, inside `#game`), the shorter `#game-hint`.
- `virtual_space/client/src/main.ts`: open and close the guide, the `?` key, fill the room lines from `init.rooms`, read `guideSeen` from the record the server sends on join, send the BASE-1 message that sets it. Room names contain student names, so they are put into the page as text, never as HTML.
- The campus server owns the student record (BASE-1, section 12). The TA brain is not touched. TA-10 (section 04) lets the TA explain the website from one file, `virtual_space/server/site-guide.md`. The guide's general text is the "Welcome" part of that file. The room lines are built from the `purpose` texts, and the campus server adds the same room lines to what it sends the TA, so the guide and the TA cannot disagree.

**How we check it.**
- Sign in as a test student with no record: the guide opens. Close it and reload: it stays closed. Sign in as the same student in another browser: it stays closed.
- The Help button and the `?` key both open the guide. With the cursor in the chat input, `?` types a question mark and opens nothing.
- With the guide open, the arrow keys do not move the avatar, Tab never leaves the box, and Escape closes it.
- Raise the version number and restart: the guide opens once for a student who had closed it.
- Change one `purpose` text and restart: the guide and the "Go to" menu both show the new text.

**Not included.** A step-by-step tour that points at parts of the screen. A video.

### CAM-2. A "Go to" menu that takes you to a room

**From:** PR 5.5, PR 7.6, Site PR 1.2 · **Status:** Do this round · **Size:** S · **Depends on:** none

**What changes.** A "Go to" button on the map opens a list of rooms. Choosing a room walks your avatar there, with the same path finding a click uses. The menu works with a mouse, a trackpad, a touch screen and the keyboard alone.

The avatar walks. It does not jump. Walking reuses code that already exists, keeps the TA Office door rule working along the way, and shows you the route once, so you learn the map.

**How it should behave.**
1. "Go to" is the first of the map buttons, at the top left of the map. In the stacked phone layout, section 03 (PAN-5) places the same button in the page header.
2. The menu lists rooms in this order. The example uses a virtual student named Sam:

```
My office           Open my handouts
TA Office           ask the TA
Library             Find lecture notes
Computer Lab        Find project repositories
Common Area         the hall
Classroom           closed (cannot be chosen)
Prep Room           closed (cannot be chosen)
Offices
  Sam's Office      virtual student
  (name)'s Office
  ...
```

3. The menu is built from the room list the server sends on join, so a new room appears in it with no change to the menu code. A row is the room's label and its `purpose` text (CAM-1). The purpose text for My office, Library and Computer Lab uses the task labels shown above. "My office" is the room the server names as your home. It is left out for a person with no office. The other offices follow in map order, each marked "virtual student" when one stands there.
4. The row of the room you are in is marked "you are here".
5. A closed room is listed but cannot be chosen. It shows the short closed note from CAM-5.
6. The TA Office row shows whether the office is free. The busy wording, and what choosing a busy office does, belong to TA-8 (section 04). Until TA-8 is built the row reads "in use", and choosing it walks you to the hall tile in front of the door. If TA-9 is built as this draft suggests, the office holds several students and is never busy, so the row is an ordinary one.
7. Choosing a row closes the menu and sends the same `goto` message a click sends, with the arrival tile of that room. The avatar walks one tile every 130 milliseconds. The longest trip, from the first office to the TA Office, is about 50 tiles, so 6 to 7 seconds. Keep this speed for menu trips so the route stays easy to follow.
8. The arrival tile is the room's spawn tile. If an AI character stands on that tile (the TA, a virtual student, later a personal agent), the arrival tile is two rows below it, so you stop in front of the character and not on top of it.
9. Arriving shows that room's panel exactly as walking in does. Choosing Library brings up the reading list and shows "Lecture notes are in the room panel." above the list. Opening your handouts from any room is OFF-1 (section 07).
10. During the walk, a click or a movement key takes over, as today. If the walk cannot start, the map message says why (CAM-3).
11. By keyboard: Tab reaches the button. Enter, Space or the Down arrow opens the menu. Pressing `G` while the cursor is not in a text field also opens it. Up and Down move through the rows and wrap around. Home and End jump to the first and last row. Enter chooses. Escape closes the menu and returns the keyboard to the button.
12. A row that cannot be chosen can still be reached with the arrows, so a screen reader reads why. Enter on it does nothing.
13. While the menu is open, the movement keys do not move the avatar.
14. A click on a map button or on the menu does not also count as a click on the map.
15. The instructor has no avatar, so the button is hidden for the instructor.

**Where in the code.**
- `virtual_space/client/src/main.ts`: build the menu from `init.rooms`, `init.home`, `shutRooms` and `latestWorld`. A small function `arrivalTile(room)` for rule 8. Send `room.send("goto", { x, y })`. The `G` key. In `WorldScene.update`, skip movement while the menu or the guide is open. The `RoomInfo` type gains `spawn` and `purpose`; the server already sends `spawn`.
- `virtual_space/client/static/index.html`: the menu and its styles, inside `#map-tools`. The button and the menu carry the roles and names that PAN-6 asks for.
- Server: no new message. `handleGoto` in `virtual_space/server/rooms/MainRoom.ts` does the walking, as it does for a click.

**How we check it.**
- From your office choose Library: the avatar walks out, crosses the hall, stops inside the Library, and the reading list and "Lecture notes are in the room panel." are visible.
- Give a first-time student no walkthrough and ask them to open a lecture note. They can find "Library: Find lecture notes" in the menu, reach the Library and open a note from the panel.
- With no mouse: press `G`, move down to Computer Lab, press Enter. The avatar arrives.
- The Classroom and Prep Room rows show a closed note and cannot be chosen.
- With a second test student inside the TA Office, the row reads "in use", and choosing it stops your avatar on the hall tile in front of the door.
- Choose an office with a virtual student: your avatar stops two tiles below it, not on it.
- Clicking "Go to" does not start a walk toward the tile under the button.
- In a phone-sized window, tap the button and then a row: the avatar walks there.

**Not included.** A search box. Walking to a classmate instead of a room. A faster walking speed for menu trips.

### CAM-3. A click that cannot be walked to says why

**From:** PR 7.6 · **Status:** Do this round · **Size:** S · **Depends on:** none

**What changes.** Every click on the map that does not start a walk gets a short reason, shown on the map, where you are looking. The server gives the reason, so a mouse user and a keyboard user read the same words.

**How it should behave.**
1. The map message is one line at the bottom center of the map. It stays for 5 seconds. A new message replaces the old one. It is also written to the hidden status region that PAN-6 adds, so a screen reader speaks it. It is not added to the chat.
2. What you see:

| You click | You see |
|---|---|
| A wall, or a point outside the map | "You can't walk there. That is a wall." |
| Inside a closed room | The room's closed note (CAM-5) |
| Inside the TA Office while it is taken | The busy message. TA-8 (section 04) owns its wording. Until then: "The TA Office is in use, one student at a time. Try again in a few minutes." This case goes away if TA-9 lets several students in. |
| A floor tile no path leads to | "There is no way to walk there right now." |
| The tile you are standing on | Nothing |
| The minimap | The view moves, as today. The first time on each visit: "The small map moves the view only. Click the big map or use Go to to walk." |

3. With the keys: walking into an ordinary wall stays silent, because the avatar plainly does not move. Walking into the wall of a closed room, or into the TA Office door while the office is taken, shows the same message a click shows.
4. Holding a key down repeats the same message at most once every 3 seconds.
5. A walk that is stopped part of the way, because someone else took the TA Office first, shows the busy message.
6. The browser no longer decides any of this by itself. It sends every map click to the server, and the server answers. There is one wording, kept in one place.
7. While the connection is down, a click cannot be answered. PAN-3 (section 03) covers what the page shows then.

**Where in the code.**
- `virtual_space/server/rooms/MainRoom.ts`: a new message from server to browser, `moveRefused`, with `{ code, text }`. The codes are `wall`, `closed`, `busy` and `nopath`. `handleGoto` sends it at each point where it returns without walking today. `handleStep` sends it for `closed` and `busy`. `walk` sends `busy` where it sends a `notice` today. A small map from client to the time of the last message holds the 3 second rule.
- `virtual_space/client/src/main.ts`: a handler for `moveRefused` that fills the map message. Remove the two checks in the `pointerdown` handler of `WorldScene.create` that answer closed and taken rooms in the browser. Show the minimap hint on the first press inside the minimap.
- `virtual_space/client/static/index.html`: the map message element (`#map-msg`, inside `#game`).

**How we check it.**
- Click a wall: the message appears within a second, and nothing is added to the chat.
- Click inside the Classroom: the closed note appears.
- With a second test student in the TA Office, click inside it: the busy message appears. Hold a key against the door for 10 seconds: the server sends no more than 4 messages.
- Click the minimap: the hint appears. Click it again: no hint.
- A test script joins as a student, sends `goto` for a wall tile and expects `moveRefused` with the code `wall`. Add it to `virtual_space/scripts/integration.ts`, next to the test that the closed rooms are sealed.

**Not included.** Making a minimap click walk the avatar. The minimap stays a way to look, not a way to move.

### CAM-4. Tell virtual students, classmates and yourself apart on the map; virtual students greet you

**From:** PR 7.2 · **Status:** Do this round · **Size:** S · **Depends on:** none

**What changes.** People and AI characters get different shapes and label colors, and your own avatar is marked. A virtual student says hello when you walk into its office. The hello is a fixed line, not a model call: a virtual student's replies cost one model call each today, and a call for every door crossed would be slow and wasteful.

**How it should behave.**

*On the map.*
1. People are drawn round: a circle 22 pixels across. AI characters stay square. That means the TA, the virtual students, and the personal agents that OFF-4 adds. The outline and shadow are the same for both.
2. The label box has three colors. A classmate's is dark, as today. An AI character's is the purple that the chat uses for AI names. Yours is the blue that the chat uses for your own lines.
3. Your label reads "(name) (you)". Your avatar has a white ring outside its outline. It is drawn above other avatars, so it stays visible when two share a tile.
4. An AI label keeps the [robot] after the name.
5. On the minimap, people are dots and AI characters are small squares. Yours stays larger, with its dark outline.
6. Shape and label color do not depend on the body color. They keep working after CAM-7, and for someone who cannot tell the colors apart.
7. The guide (CAM-1) shows the three kinds side by side.
8. The instructor has no avatar, so nothing is marked as "you" for the instructor.

*The greeting.*
9. When your avatar enters an office where a virtual student stands, the virtual student says to you, half a second later:
   "Hi, I'm (name). I'm a virtual student: an AI that chats like a classmate, not a real person. Say something in the chat and I'll answer. For questions about the course, go to the TA Office."
10. It is an ordinary chat line from the virtual student. Only you see it. A classmate already in the office does not.
11. Each virtual student greets you once per connection. Walking out and back in does not repeat it. Reloading the page does.
12. If you have left the office before the half second is over, nothing is sent.
13. No model is called. The line is not added to the room lines that the model reads for later replies. The server writes one log line of type `greeting`, with the virtual student's name and the room.
14. Replies after that work as they do today.

**Where in the code.**
- `virtual_space/client/src/main.ts`: `WorldScene.updateEntities` (circle or square by `kind`, the ring and the drawing order for your own avatar, the label style), `labelFor`, `drawMiniMarkers`. Every avatar the server sends already carries `kind`, so rules 1 to 8 need no server change.
- `virtual_space/server/rooms/MainRoom.ts`: `checkBoards` already notices when a client's avatar changes room (`lastRoom`). Add the greeting there. If the new room is the home of an agent other than the TA, and this client is a student who has not been greeted by that agent, schedule the line with `this.clock.setTimeout` and send it to that one client as a `chat` message with `kind: "agent"`. Keep the set of greetings per session, and clear it in `onLeave`.
- `virtual_space/server/agents.ts`: a function `greetingFor(def)` that returns the fixed line.
- TA-7 (section 04) has the TA greet you in the TA Office. It can use the same hook.

**How we check it.**
- With two test students and one virtual student on screen, the three look different in shape and in label color, and your own has the ring and "(you)".
- Take a screenshot and remove the color: you can still tell the three kinds apart.
- Walk into a virtual student's office: the greeting appears within a second. The server log shows a `greeting` line, and no "is typing" line appeared.
- Walk out and back in: no second greeting.
- A second test student who is already in the office does not see the greeting meant for the first.

**Not included.** Clicking an avatar to see who it is. Whether a personal agent greets visitors (OFF-4, section 07). How AI lines look in the chat (section 03).

### CAM-5. Closed rooms say why they are closed and when they open

**From:** PR 7.3 · **Status:** Do this round · **Size:** S · **Depends on:** CAM-3

**What changes.** Each closed room carries a short note that says it is closed on purpose and what will open it. The note shows on the map, in the map message, in the "Go to" menu and in the guide. The instructor writes it in one place, next to the switch that opens the room.

**How it should behave.**
1. In the map file, each room that can be closed has a note beside its switch. The note has two texts: `short`, at most 40 characters, drawn on the map, and `long`, at most 160 characters, one or two sentences.
2. Starting texts:

| Room | `short` | `long` |
|---|---|---|
| Classroom | "Opens for live class sessions." | "The Classroom is closed for now. It will open when class sessions run on the campus." |
| Prep Room | "Will reopen as a meeting room." | "The Prep Room is closed for now. It will reopen as a meeting room for students." |

   The Classroom opens with CLS-1 (section 08) and the Prep Room with RMS-1 (section 09). Those sections may change these texts.
3. On the map, the floor of a closed room is drawn greyed. Two lines sit in the middle of the floor: "CLOSED FOR NOW" and the `short` text. Nobody can stand there, so nothing covers them.
4. The room's name no longer carries the [construction sign]. The sign reads "CLASSROOM" or "PREP ROOM".
5. Clicking inside a closed room, or walking into its wall from the hall with the keys, shows the `long` text in the map message (CAM-3).
6. The "Go to" menu shows the room with its `short` text, and the row cannot be chosen (CAM-2). The guide lists the room with its `long` text (CAM-1).
7. To open a room, the instructor turns its switch on and restarts the site. A restart is needed today too, because the map is built at start. The door appears, and the greying and the note disappear everywhere. Nothing else needs editing.
8. A closed room with no note shows "Closed for now."

**Where in the code.**
- `virtual_space/server/map.ts`: keep `CLASSROOM_OPEN` and `PREP_ROOM_OPEN` as they are, so sections 08 and 09 open a room by setting one flag. Add `CLOSED_NOTES` directly under them, keyed by room id. `RoomDef` gains an optional `closedNote` with `short` and `long`, set only while the room is closed. Remove the emoji from the two labels.
- `virtual_space/server/rooms/MainRoom.ts`: `handleGoto` and `handleStep` send `moveRefused` with the code `closed` and the `long` text. For the keys, the rule is: the next tile is a wall, and the tile after it in the same direction lies in a closed room.
- `virtual_space/client/src/main.ts`: the grey floor in `drawWorld`, the two lines in `WorldScene.create`, the menu row and the guide line. The `RoomInfo` type gains `closedNote`.
- `virtual_space/scripts/integration.ts` already checks that both rooms are marked closed and have no door. Add a check that each closed room has a note.

**How we check it.**
- Both closed rooms show a grey floor and the two lines, readable at the normal zoom.
- Click inside the Prep Room: the map message reads "The Prep Room is closed for now. It will reopen as a meeting room for students."
- Walk down into the wall above the Classroom with the arrow keys: the same kind of message appears.
- Change a `long` text and restart: the map message, the menu and the guide all show the new text.
- Set `PREP_ROOM_OPEN` to true and restart: the room has a door, a normal floor and no note, and the menu row can be chosen.

**Not included.** A countdown or a calendar date on the room. Editing the note from the instructor's panel (see the open questions).

### CAM-6. Name labels never cover a room sign

**From:** PR 2.9 · **Status:** Do this round · **Size:** S · **Depends on:** none

**What changes.** Room signs move from the floor to the wall above each room, where nobody can stand. Signs are also drawn on top of avatars and labels. A sign can then be read no matter where anyone stands.

**How it should behave.**
1. Each sign is drawn on the row of wall tiles directly above its room, in the upper half of that row.
2. A sign is centered over its room. The exception is a room whose door is in that wall: there the sign sits to the left of the door and ends 6 pixels before the door tile. Today that is the Library, the Computer Lab and the TA Office.
3. The hall's sign goes on the wall between the offices and the hall, centered. That spot falls between two office doors.
4. Signs are drawn above avatars and name labels.
5. The text, font and size of a sign stay as they are: capitals, the [pin] on the Library and the Computer Lab, the [padlock] on the TA Office while it is taken. When the padlock appears, the sign grows to the left, away from the door.
6. Name labels stay where they are, 22 pixels above the avatar.
7. The result: no tile you can stand on lies under a sign, so no avatar's body can cover one. A label that reaches up to the wall touches at most the edge of a sign, and the sign is on top.
8. The minimap still shows no signs.

The positions above are computed from the font sizes in the code. The builder adjusts them by eye if a sign touches a door.

**Where in the code.** `virtual_space/client/src/main.ts`: the loop in `WorldScene.create` that fills `roomLabels` (position, anchor and drawing order), `refreshDoors` (the padlock sign keeps its right edge), `doorOfRoom`. No server change.

**How we check it.**
- As a test student whose display name is 20 characters or longer, walk through the TA Office door and stand on each tile of the top two rows: "TA OFFICE" is fully readable every time.
- Do the same in the Library and the Computer Lab.
- Stand on the TA Office door tile: the sign is fully readable.
- Have a second test student enter the TA Office: the padlock appears in front of the sign text, and the sign does not reach over the door tile.
- All 16 signs are visible, and no sign overlaps another.

**Not included.** The labels of two avatars on neighboring tiles can still overlap each other. A long name on an office sign can still be wider than the office.

### CAM-7. Students choose how their avatar looks

**From:** PR 6.6 · **Status:** Decide (suggested: a smaller version) · **Size:** M · **Depends on:** BASE-1, CAM-4

**What changes.** Each student picks how their avatar looks, so classmates can be told apart at a glance and the campus feels more like theirs.

**Options.**
- **A. Leave it.** No work. After CAM-4 you can find yourself, but all classmates still look alike.
- **B. A color and a mark.** You pick one of eight colors, and a mark drawn on the avatar: your initials or one of a few symbols. The choice is saved in your student record. About a day of work. It adds a few bytes of saved data per student. There is nothing to moderate, because every possible choice comes from a fixed list.
- **C. A drawn character or a photo.** A bitmoji-style builder or a picture upload, as PR 6.6 asks. Several days of work, plus the problems listed below.

**Suggested.** B. It gives most of what the suggestion wants, a look of your own that classmates learn to recognize, and it needs no new storage and nobody to review pictures.

**Why a photo upload waits.**
- *Storage.* The site keeps its saved data as a few small text files and copies the whole folder to storage every couple of minutes. Pictures are far bigger than text. They would make every copy larger and slower.
- *Moderation.* An uploaded picture is shown to the whole class. Somebody has to look at each one before it appears and take down any that do not belong. Today the only person who could do that is the instructor.
- *Privacy.* A photo of your face is personal data. The site would need a rule for who may see it, a way to delete it, and an answer for students who do not want their face shown.
- *Size.* An avatar is 22 pixels wide. A face cannot be recognized at that size, so a photo would also need a larger profile card, which is a feature of its own.

**How it should behave (option B).**
1. "My avatar" is the third of the map buttons. It opens a small box with eight color swatches, a mark field, a live preview of the avatar, and "Save" and "Cancel".
2. The eight colors are a fixed list kept in one place in the server code: blue (today's color, and the default), green, orange, red, pink, teal, yellow and grey. There is no purple, because purple is the TA's color.
3. The mark is drawn in dark ink or in white, whichever stands out more against the color. Every color in the list must reach a contrast of at least 4.5 to 1 with its mark. Each swatch has its color name as text, for screen readers.
4. The mark is one of three things: nothing; one or two characters from A to Z and 0 to 9, typed by you and shown in capitals; or one of eight symbols from a fixed list (star, heart, leaf, sun, moon, bolt, music note, paw). The default is the first letter of your display name.
5. The mark is drawn in the center of the avatar, bold, 10 pixels high. The name label does not change.
6. "Save" sends the choice to the server. The server checks that the color is in the list and that the mark is allowed. Anything else is refused, the old look stays, and the box shows "That choice is not available."
7. On success the server saves `avatar.color` and `avatar.mark` in your student record (BASE-1), changes your avatar, and tells everyone on the campus. Classmates see the new look within a second, without reloading.
8. The look comes back on your next visit, on any device.
9. A student can change the look once every 5 seconds. A change sent sooner is refused with "Wait a moment before changing again."
10. The minimap uses the chosen color.
11. The shapes, the ring and the label colors from CAM-4 stay. No choice here can make a person look like an AI character.
12. A signed-in person with no student record keeps the default look, and the button is hidden. It is hidden for the instructor too.
13. There is no upload control, and no route on the server accepts a picture.

**Where in the code.**
- A new file `virtual_space/server/avatars.ts`: `AVATAR_COLORS` (name to color value), `AVATAR_SYMBOLS`, and `validAvatar(color, mark)`. The two lists are sent to the browser in `init`, so they are written once.
- `virtual_space/server/rooms/MainRoom.ts`: `Entity` gains an optional `mark`. `onJoin` reads `avatar` from the student record and sets `color` and `mark` on the new avatar. Today it sets one fixed color there. A new room message `setAvatar` with `{ color, mark }`: check it, save it through BASE-1, change the avatar, call `broadcastWorld`, and answer with `avatarAck` holding `ok` and a note. If BASE-1 defines one general message for changing the record, use that message. The checks still run on the server.
- `virtual_space/client/src/main.ts`: the button and the box. `updateEntities` draws the mark, and updates the body color when it changes. Today the color is set only when the avatar is first drawn.
- `virtual_space/client/static/index.html`: the box and its styles.

**How we check it.**
- Student A picks green and "AB". Student B, in another browser, sees the change within a second.
- A reloads, then signs in on another device: the look is still there.
- Restart the server: the look is still there.
- A script sends `setAvatar` with a color that is not in the list, and then with a three-letter mark: both are refused, and nothing changes for other students.
- A script computes the contrast of every color in the list against its mark: all reach 4.5 to 1.
- Two saves within 5 seconds: the second is refused with the wait message.

**Not included.** Photos, drawn characters, hats and other accessories. Showing the mark in the chat. Changing how the TA or the virtual students look.

## Open questions

2. CAM-3: the busy message proposed here does not name the student who is inside the TA Office. One of today's two messages does. Should the name be dropped?
3. CAM-4: how many virtual students are on the live site? If students hold every office that has a character, there are none, and the greeting has nobody to say it until OFF-4 adds personal agents.
4. CAM-5: is it enough that the closed-room notes are edited in the code and take effect at the next restart, or should the instructor be able to edit them from the instructor's panel?
5. CAM-7: do we build option B this round, or leave avatars as they are after CAM-4?
