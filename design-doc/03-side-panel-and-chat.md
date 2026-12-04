# 03. Side panel and chat window

The side panel is the column to the right of the map. It shows what the room you are in offers, and the chat box. This section covers how the panel is laid out, how the chat box behaves, the messages you see when something is loading or has failed, and how the page works on small screens and with a screen reader.

What the TA writes in the chat belongs to section 04. The lists inside the panel belong to their own sections: readings to 05, announcements to 06, handouts to 07.

## What exists now

### Layout

The page is one row: the map on the left, the panel on the right. The panel is exactly 400 pixels wide and as tall as the window. Nothing in it can be collapsed, resized or moved.

The panel stacks up to three cards for a student:

1. **Header.** The site title and one line that says who you are, with your name and your sign-in address.
2. **Room card.** Shown only in a room that has a board: any office, the Library, the Computer Lab. It holds the room's lists and the board. In the Library that is the "up next" lines, the shelf of readings in a box 190 pixels tall, and the board in a box 180 pixels tall.
3. **Chat card.** The title "Chat", the messages, a typing line, the input and a Send button.

The chat card gets whatever height is left after the other cards, with a floor of 180 pixels for the whole card. So the chat is smallest in the Library, where the room card is largest. When the cards need more height than the window has, the extra spills below the panel and the whole page scrolls.

Code: `virtual_space/client/static/index.html` (`#app`, `#game-col`, `#side`, `#side-head`, `#board-card`, `#chat-card`); `virtual_space/client/src/main.ts` (the `board` message handler, which shows or hides the room card).

### The chat box

- A message reaches everyone whose avatar is in the same room. The hall counts as one room.
- The title is always "Chat" and the input always says "Say something (same-room chat)…". Nothing near the chat box says which room you are in or who else is there. Each past message carries a small grey tag with the room it was said in.
- The first line in the chat is "Connected. You're in (your office) - walk out through the door to the halls." It stays on screen after you leave your office.
- The input is one line. The server cuts a message to 500 characters without telling you.
- Every new line scrolls the chat to the bottom, even if you had scrolled up to reread something.
- The messages live only in the page. Section 04 (TA-5) covers bringing them back after a reload.

Code: `virtual_space/client/src/main.ts` (`addMsg`, `renderRich`); `virtual_space/server/rooms/MainRoom.ts` (`handleChat`, `sendToRoomClients`).

### Loading and failure messages

Each list in the panel has its own wording, and none has a way to try again:

| List | While loading | When empty | When the request fails |
|---|---|---|---|
| Readings | "Fetching the reading list…", first visit only | "No readings posted yet." | "The reading list is unavailable right now." only if the reply cannot be read at all. If the TA brain is down, the server answers with an error and an empty list, the client does not look at the error, and you see "No readings posted yet." |
| Repositories | nothing | "No project repositories posted yet." | The same text as empty |
| Handouts | nothing | "No handouts yet." | The same text as empty |
| Board | nothing | "Nothing pinned yet." | nothing |

To retry, you leave the room and walk back in.

Connection messages appear as lines in the chat:

- Before the first reply from the server, the map area is empty and the header shows a placeholder name.
- If the first connection fails: "Failed to connect: (error)". Nothing retries.
- If the connection drops: "Connection lost - reconnecting…". The client tries eight times over about 75 seconds and prints nothing in between. Then "Reconnected.", or it reloads the page, or it prints "Couldn't reconnect. Reload the page to rejoin."
- While disconnected, the input and Send still look usable. Text you send is cleared and lost.
- When the TA brain cannot be reached, the TA says a fixed line that includes an instruction meant for a developer.

Code: `virtual_space/client/src/main.ts` (the shelf, repository and handout fetches, `renderHandouts`, the reconnect loop); `virtual_space/server/index.ts` (the `/api/materials` route); `virtual_space/server/rooms/MainRoom.ts` (`TA_OFFLINE_MSG`).

### Idle rules

There are three clocks, and only one of them warns you.

| Clock | Where it runs | After how long | What happens | Warning |
|---|---|---|---|---|
| Idle disconnect | Browser | 15 minutes with no key press, click, scroll wheel or touch | The page disconnects and shows a full-screen "Disconnected after 15 minutes of inactivity" with a Rejoin button | None |
| Walk home | Server | 10 minutes without moving or chatting, outside your own office | Your avatar is walked back to your office | None |
| TA Office | Server | 5 minutes without a chat message in the TA Office | Your avatar is walked back to your office so the next student can enter | A chat line at 4 minutes |

Moving the mouse does not count as activity for the idle disconnect. Neither does reading a reading or a handout in another tab. The disconnect screen says "Your conversation is saved." The TA brain does keep the conversation, but nothing puts it back on your screen.

After you press Rejoin, the map stops following your avatar. Rejoin gives you a new avatar, but the scene turns on following once, with a `following` flag that is never reset, so the camera stays on the old, removed avatar.

Code: `virtual_space/client/src/main.ts` (the idle timer and overlay); `virtual_space/server/rooms/MainRoom.ts` (`sweepSoloRooms`, `HOME_IDLE_MS`, `SOLO_WARN_MS`, `SOLO_IDLE_MS`).

### Small screens

The page has no rules for small screens. The map column has a floor of 480 pixels and the panel is 400 pixels, so the page needs about 920 pixels of width. On a narrower screen the row does not wrap: the panel runs off the right edge and you scroll sideways to reach the chat.

Tapping a tile to walk probably works on a touch screen, through the game library. Not verified on a device. There are no on-screen arrows, and no way to look around the map by touch except dragging on the minimap.

### Screen readers and keyboards

- The page has no ARIA attributes at all. A screen reader is not told when a new chat message arrives.
- The chat input has no label, only placeholder text.
- Inputs remove the browser's focus outline.
- The map is a canvas with no text alternative. Room signs, name labels and the padlock on the TA Office exist only as pixels.
- The idle screen is not marked as a dialog.
- Walking with the arrow keys works whenever the cursor is not in an input. There is no key to jump to the chat input or back to the map.

## What students reported

- The chat is too small where there is the most to read. In the Library on a 1024 by 768 screen it is about three lines tall, and the shelf shows 4 of 17 readings. (PR 2.5)
- Students want to fold parts of the panel away while they explore, and to get the chat back with its content intact. (PR 1.2)
- The chat "kept saying" a student was in their own office while they stood in the Library and then the TA Office. That is the first chat line, which names your office and never updates. Nothing else says where you are. (PR 2.9)
- The Library showed "Fetching reading list..." for a long time, and the chat said "Connection lost" at one point. A student cannot tell whether to wait or to refresh. (PR 7.5)
- Handouts need a Retry button for when they fail to load. Today a failed handout request looks the same as having no handouts. (Site PR 1.4)
- After 15 minutes without a key press or click the tab disconnects with no warning. This happens while a student reads course material in another tab. (PR 5.4)
- At about 600 pixels wide the page scrolls sideways and the Send button is off the screen. (PR 2.10)
- Screen reader users do not hear the TA's replies. The chat input and the map have no labels. (PR 2.10)

## Proposed updates

### PAN-1. Collapse the room panel, or switch between Chat and Room tabs

**From:** PR 1.2, PR 2.5 · **Status:** Do this round · **Size:** M · **Depends on:** none

**What changes.** Every card in the panel can be folded to its title bar. The chat gets an Expand button that gives it the whole panel. The panel scrolls inside itself, so nothing spills below it.

We chose folding cards over two tabs. With tabs, a student reading the shelf cannot see a reply arrive. With folding, both can stay open on a tall screen, and one click gives the chat all the room on a short one.

Other updates add things to the panel. So that they agree, this is the order of the panel from top to bottom once they are built:

| Part | What it holds | Folds? |
|---|---|---|
| Header | Who you are, the connection state (PAN-3), the bell (ANN-2), and links to "My handouts" (OFF-1) and "My conversations" (TA-6) | No |
| News card | The "This week" line (ANN-3), then the latest announcements (ANN-1) | The line never folds. The announcements do. |
| Room card | The lists and board of the room you are in | Yes, as a whole and list by list |
| Chat card | The messages, the TA's status line (TA-9), the Leave button in the TA Office (TA-7), the input | Yes |

The "Go to", "Help" and "My avatar" buttons are not in the panel. They sit at the top left of the map (section 02).

**How it should behave.**
1. The room card and the chat card each have a title bar with a fold control at the right end. Clicking the title bar or the control folds the card to just its title bar. Clicking again opens it.
2. Inside the room card, each list (readings, repositories, handouts, board) has its own fold control.
3. Folding the chat keeps every message. Opening it shows the same messages, scrolled to where they were.
4. The chat title bar has an Expand button. Expand folds every other card, so the chat fills the panel under the header and the "This week" line. The button then reads Restore, and Restore puts the cards back as they were.
5. While the chat is folded and a new message arrives, its title bar shows a count, for example "Chat (2 new)". Opening the chat clears the count.
6. The chat card is never shorter than 280 pixels while open. If the open cards do not fit, the panel shows its own scroll bar. The page itself does not scroll because of the panel.
7. The shelf and board boxes lose their fixed 190 and 180 pixel heights. They take the height they need, up to half the panel.
8. If you have scrolled up in the chat, a new message does not pull you to the bottom. A "New messages" button appears at the bottom edge of the chat. Clicking it jumps down. If you were already at the bottom, the chat follows new messages as it does today.
9. Which cards are folded is remembered in the browser, per device. It is a layout choice, so it is not part of the student record.

**Where in the code.** `virtual_space/client/static/index.html`: title bars and fold controls for `#board-card`, `#chat-card` and the four lists; `overflow-y: auto` on `#side`; the new minimum height. `virtual_space/client/src/main.ts`: fold state read from and written to `localStorage`, the Expand and Restore logic, the unread count on the chat title, and a change to `addMsg` so it scrolls only when the reader is at the bottom. No server change.

**How we check it.**
- At 1024 by 768 in the Library, press Expand: the chat shows at least 15 lines of text.
- Fold the chat, have the TA answer, open the chat: the answer is there and the title showed "(1 new)".
- Fold the room card, reload the page: it is still folded.
- Scroll up in a long chat, receive a message: the view does not move and the "New messages" button appears.
- With every card open on a 768 pixel tall window, the page has no vertical scroll bar caused by the panel.

### PAN-2. Show the current room next to the chat box

**From:** PR 2.9 · **Status:** Do this round · **Size:** S · **Depends on:** none

**What changes.** The chat title names the room you are in and says how many others are there. The input says who your message will reach.

**How it should behave.**
1. The chat title reads "Chat in: (room name)", for example "Chat in: Library". It changes the moment your avatar enters another room.
2. After the room name it says who else is there: "just you", "1 other here" or "N others here". The count includes classmates, virtual students and the TA.
3. The input's placeholder follows the room: "Message everyone in the Library" in a shared room, "Ask the TA" in the TA Office, "Message (name)" in the office of a virtual student.
4. Once TA-9 is built, what you type in the TA Office goes to the TA alone. The title there reads "Talking to: the TA (private)" and shows no count of others.
5. The first chat line becomes "Connected." It no longer names a room.
6. The room tag on each past message stays, so you can still see where an old message was said.

**Where in the code.** `virtual_space/client/src/main.ts`: the client already knows every room's rectangle from the `init` message and every avatar's position from `world` and `moved`. Compute the current room and the count there, and update the title and placeholder. Change the first line in the `init` handler. `virtual_space/client/static/index.html`: the chat title element. No server change.

**How we check it.**
- Walk from your office to the hall to the Library: the title reads your office name, then "Common Area", then "Library", each within a second of crossing the door.
- With two test students in the Library, each sees "1 other here".
- In the TA Office the placeholder reads "Ask the TA".

### PAN-3. Clear loading and failure messages, with a Retry button

**From:** PR 7.5, Site PR 1.4 · **Status:** Do this round · **Size:** S · **Depends on:** none

**What changes.** Every list in the panel uses the same three states: loading, empty and failed. A failed list has a Retry button. The connection has a status marker in the header, and you cannot lose a message by sending it while disconnected.

**How it should behave.**
1. Loading: the list shows "Loading…" each time it is fetched and has nothing to show yet. If the request takes more than 8 seconds the text becomes "Still loading. This can take a moment when the site has just woken up."
2. Empty: the wording stays as it is today ("No readings posted yet." and so on). It is shown only when the server answered successfully with an empty list.
3. Failed: "Could not load (the readings, the repositories, your handouts, the board). Retry". Retry repeats the request. A reply with an error status counts as failed, even when it has a body.
4. The header shows the connection state as a word with a colored dot: Connected, Reconnecting, Disconnected.
5. While reconnecting, the chat shows one line that updates in place: "Connection lost. Reconnecting, attempt 3 of 8."
6. While not connected, the chat input is disabled and reads "Reconnecting…". Text already typed stays in the input.
7. If the first connection fails, the map area shows "Could not connect." and a Retry button, in place of an empty box.
8. Before the first reply from the server, the header reads "Connecting…". The placeholder name is removed.
9. When the TA brain cannot be reached, the TA says: "I can't answer right now. Please try again in a few minutes." The developer instruction is removed from the text students see. It stays in the server log. TA-9 (section 04) later replaces this line with a message that quotes your question and offers "Try again".
10. The chat input stops at 500 characters. From 400 characters on, a counter shows how many are left.
11. The handout list is fetched again when you come back to the campus tab, so the "X of N sections graded" line is current after you rate a handout in another tab.

**Where in the code.** `virtual_space/client/src/main.ts`: one small helper that fetches a list and draws the three states, used by the shelf, the repository list and `renderHandouts`; a check of `response.ok`; the status marker; the changes to the reconnect loop and to the send handler; a `visibilitychange` listener for the handout list. `virtual_space/client/static/index.html`: the status marker, `maxlength` on the input, the counter. `virtual_space/server/rooms/MainRoom.ts`: the text of `TA_OFFLINE_MSG`, until TA-9 removes it.

**How we check it.**
- Stop the TA brain and walk into the Library: the shelf reads "Could not load the readings. Retry". Start the brain and press Retry: the shelf fills.
- Block `/api/handouts` in the browser's developer tools: the handout list shows the failed state, not "No handouts yet."
- Cut the network: the status reads Reconnecting, the input is disabled, and typed text is still there after the connection returns.
- Ask the TA a question with the brain stopped: the reply contains no developer instruction.

### PAN-4. A warning before the idle disconnect

**From:** PR 5.4 · **Status:** Do this round · **Size:** S · **Depends on:** none

**What changes.** You get a warning two minutes before the page disconnects you, and one minute before the server walks your avatar home. More kinds of activity count as being present. The idle time stays at 15 minutes.

**How it should behave.**
1. After 13 minutes without activity, a bar appears across the top of the panel: "Still there? You will be disconnected in 2:00." with a "Stay connected" button. The time counts down.
2. Pressing the button, or any activity, removes the bar and restarts the 15 minutes.
3. Activity now also includes moving the mouse over the page and scrolling inside the panel, not only key presses, clicks, the scroll wheel and touches.
4. While the bar is showing, the browser tab's title reads "Still there? (campus)" so the warning can be seen from another tab. The title goes back when the bar goes.
5. If the 15 minutes run out, the disconnect screen appears as today. Its second line becomes "The campus stops running when nobody is using it. Press Rejoin to come back." Once TA-5 is built, your TA conversation is shown again after you rejoin.
6. One minute before the server walks you home, you get a chat line: "You will be walked back to your office in 1 minute. Move or chat to stay."
7. After Rejoin, the map follows your new avatar. This is broken today (see "Idle rules") and is fixed here.
8. With the campus open in more than one tab of the same browser, activity or "Stay connected" in any tab restarts the 15 minutes in every tab and removes the bar in all of them.

**Where in the code.** `virtual_space/client/src/main.ts`: the idle timer (a second threshold at 13 minutes, the bar, the extra activity events with a throttle, the tab title, a `BroadcastChannel` that shares the last activity time between tabs), the overlay text, and the camera-follow guard in the scene. `virtual_space/server/rooms/MainRoom.ts`: a warning step before `HOME_IDLE_MS`, in the same sweep that walks students home.

The TA Office clock keeps its own warning. Section 04 (TA-9) decides whether that clock stays.

**How we check it.**
- With the idle time set to 3 minutes for a test, the bar appears at 1 minute with a running countdown. Pressing "Stay connected" removes it and no disconnect follows.
- Moving the mouse during the countdown removes the bar.
- Stand in the Library without moving, with the walk-home time set to 2 minutes: the warning line arrives at 1 minute and the walk happens at 2.
- After a forced disconnect and Rejoin, walking moves the view with the avatar.
- Open the campus in two tabs and wait until the bar shows in both. Press "Stay connected" in one: the bar goes in both, and neither tab disconnects.

### PAN-5. A layout that works on phones

**From:** PR 2.10 · **Status:** Decide (suggested: a smaller version) · **Size:** M · **Depends on:** CAM-2

**What changes.** Below a certain width the page stacks into one column, so the chat, the lists and the Send button are always on screen.

**Options.**
- **A. Leave it.** The campus stays a laptop page. Phone users wait for the plain website (WEB-1 in section 11). Costs nothing. Phones stay unusable until then.
- **B. A stacked layout.** One column on narrow screens, with a switch between the map and the panel. Moving around relies on tapping a tile and on the "Go to" menu (CAM-2). About a day of work, almost all of it styling.
- **C. Full touch support.** B plus on-screen arrows, pinch to zoom and dragging the map. Several days, and it needs testing on real phones.

**Suggested.** B. It fixes what was reported, which is the sideways scroll and the missing Send button. The "Go to" menu already gives a dependable way to move without a keyboard, so on-screen arrows can wait.

**How it should behave (option B).**
1. At 900 pixels wide or less, the page is one column with no sideways scroll, down to 360 pixels.
2. Two buttons at the top switch the view: Map and Panel. The page opens on Panel. On wide screens the "Go to" and "Help" buttons sit at the top left of the map (section 02). In this layout they move into the header, so they are reachable in both views.
3. In the Panel view, the panel takes the full width and height. The input and Send stay at the bottom of the screen, above the on-screen keyboard.
4. In the Map view, the map takes the full width and the height left under the buttons. Tapping a tile walks there.
5. When a message arrives while you are in the Map view, the Panel button shows a count.
6. The long line of control hints under the map is hidden in this layout. The welcome guide (CAM-1) carries that text.
7. Above 900 pixels nothing changes.

**Where in the code.** `virtual_space/client/static/index.html`: one `@media (max-width: 900px)` block and the two buttons. `virtual_space/client/src/main.ts`: the view switch, a resize call to the game when the map becomes visible, the count on the Panel button. No server change.

**How we check it.**
- In the browser's device mode at 375 by 667 and at 360 by 800: no horizontal scroll bar, the Send button is visible, a message can be sent and the TA's reply read.
- Tap a tile in the Map view: the avatar walks there. Not verified on a real phone until tested on one iPhone and one Android phone.
- At 1024 pixels wide the page looks as it did before.

### PAN-6. Labels and live regions for screen readers

**From:** PR 2.10 · **Status:** Do this round · **Size:** S · **Depends on:** CAM-2

**What changes.** A screen reader announces new chat messages, notices and room changes. Every control has a name. The page can be used with the keyboard alone.

**How it should behave.**
1. The chat log is marked as a log that announces additions politely. A new message is read as "(sender), (text)".
2. The chat input has the label "Message" followed by the room name, matching PAN-2.
3. A hidden status region announces room changes ("You are now in the Library"), system notices, the connection state, the message shown when a move is refused (CAM-3) and "The TA is thinking…" (TA-9).
4. The map canvas has a text alternative: "Campus map. Use the Go to menu to move between rooms." The "Go to" menu (CAM-2) is the way to move without seeing the map.
5. Inputs, buttons and links show a visible focus outline.
6. Controls that are a single symbol get a spoken name: "Download (reading title)" for the shelf's arrow, "Fold" and "Open" for the fold controls of PAN-1.
7. The idle screen and the idle warning are marked as a dialog and an alert. Focus moves into the dialog and stays there until it closes.
8. Pressing `/` while the cursor is not in an input moves it to the chat input. Pressing Escape in the chat input returns the keyboard to the map, so the arrow keys walk again.
9. Arrow keys that move the avatar do not also scroll the page.

**Where in the code.** `virtual_space/client/static/index.html`: `role="log"` and `aria-live="polite"` on `#chat-log`, a label for the input, a visually hidden `aria-live` region, `role="img"` and `aria-label` on the game container, the focus styles. `virtual_space/client/src/main.ts`: writing to the status region from the notice, room-change and connection handlers; `aria-label` on the generated controls; the two keyboard shortcuts; `preventDefault` on arrow keys when they move the avatar; dialog semantics and a focus trap in the idle overlay. No server change.

**How we check it.**
- With VoiceOver or NVDA running, ask the TA a question: the reply is read aloud without moving focus.
- Walk into the Library: "You are now in the Library" is read.
- An automated accessibility scan of the page (axe) reports no critical or serious problems.
- Unplug the mouse: sign in, open the "Go to" menu, reach the Library, open a reading, send a chat message, all by keyboard.

## Open questions

1. PAN-5: do we build the stacked layout this round, or leave phones to the plain website (WEB-1)?
