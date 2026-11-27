# Changelog

What changed in each Claudictive release. The same notes, sometimes with more detail, are at [claudictive.com/changelog](https://claudictive.com/changelog).

Claudictive is distributed through the [Overwolf store](https://www.overwolf.com/app/claudictive-claudictive). Overwolf reviews each version before it goes live, so a version can appear here a few days before it reaches everyone.

## v0.9.2 (2026-11-27)

Send now, overlay skins and calmer game starts.

### New

- **Send now:** a message waiting in the "Queued" bar can go out right away. Press Send now on the bar, or <kbd>Ctrl+Enter</kbd> in the chat box. Claude reads it after its current step, or stops to read it. The button only shows when your session can take it.
- **Overlay skins:** pick a look for the in-game overlay in all games, or give one game its own, in the in-game Settings or the hub's Settings. The first new skin is Control Room.
- When a game has a skin made for it, the overlay offers it once: Try it, then Keep or Undo, or No thanks. Factorio is the first game with its own skin.
- The hub's contact and feature form now sends your message to us. Before, it only saved it on your PC. It is sent only when you press send.
- A Feedback section in the hub's Settings and a Feedback form in the in-game Settings.
- Links to the Claudictive Discord in the hub's Help screens and in Settings.

### Game starts and game ends

- For the first 15 seconds of a game, the in-game window waits while the game loads. Press your overlay hotkey (<kbd>Ctrl+Alt+G</kbd> by default) to open it sooner. A question or an approval from Claude still shows at once.
- In a game Claudictive is still testing (Factorio for now), a one-time notice says so, with a button to turn the in-game window off for that game.
- Turning a game off in the hub's Settings, under Game Selection, now keeps the in-game window away from it even while you play.
- After each game, Claudictive checks whether the game closed normally. If it did not, a pop-up offers Send a report. The report can include a short extract of that game's Overwolf log with folders and names removed; you can untick it, and Preview shows what will be sent.

### Improved

- The Scratch tab is now Quick chat: a "+" tab at the end of your tabs. Ask Claude anything there, no project needed. `/new` still starts a fresh chat.
- In the tab list, each project has its own show or hide switch. Arrow keys move, Enter opens, Space or H shows or hides.
- A session needs Claude Code 2.1.311 or newer to take messages from the game. When yours is older, the overlay says so and offers Update for me, which runs only once you allow it.
- The hub's Live board shows a "Get ready to play" panel when a terminal needs an update or a restart before you play.
- If the in-game window stops responding, Claudictive refreshes it and keeps the text you have not sent. If that does not help, it asks before relaunching itself.
- Clearer messages when a Claude Code window was stopped with Esc, or closes without answering.

### Usage stats

- The last setup screen has a "Usage stats" card with one switch. It starts off in the EU, the EEA, the UK, Switzerland and a few nearby territories, and whenever your region is unknown. Elsewhere it starts on. Nothing is saved until you press Go play.
- With analytics on, the app also reports how and when you open the in-game chat in each game, and whether each game closed normally. Never what you typed or what Claude answered.
- You can change your choice at any time in Settings > Privacy & Data. The [privacy policy](https://claudictive.com/privacy) lists every detail.

### Fixed

- A question that stays open in your terminal now stays in the game too, even when it waits a long time.
- An old approval request left behind by Claude Code no longer comes back again and again.
- When you send from the game into your open session, the status line shows Claude working right away.
- On a narrow hub window, the 5-hour and weekly usage meters now wrap together.

## v0.9.1 (2026-11-15)

A fix for a freeze when a game ends. Nothing else changes.

### Fixed

- If Claude ran long git commands while you played, the hub and the in-game overlay could stop responding at the end of the game, while the match summary was being built. The summary no longer gets stuck.

## v0.9.0 (2026-11-04)

A live board for your second screen, and a summary after every game.

### Live board

- One card per open Claude Code terminal: whether it has a question, needs you, is working or is done, plus its project, mode, model and what it is doing right now.
- A context bar on each card, with a heads-up when the session will compact soon.
- Your plan's 5-hour and weekly usage with reset times.
- These figures need a current Claude Code. A terminal without them tells you how to get them.
- Raw commands are never shown on the board, only Claude's own description of what it is running, because a second screen can end up on stream.

### Match summaries

- After a game, a summary of what Claude finished while you played: working time, tasks, files changed, commits, and time by project.
- Your last 30 summaries stay on your PC and are never sent anywhere.
- The hub switches to the Live board when a game starts and to your summary when it ends.

### In game

- Each tab shows what its terminal is doing: a green dot while Claude works, an orange dot when it needs you, and a check when it just finished.

### Removed

- The old Dashboard, Sessions and Stats screens, with message counts, streaks and milestones.

## v0.8.26 (2026-10-30)

Your real session in game, one tab per terminal.

### Your real session, in game

- Messages you send in game run inside your open Claude Code session, through a small Claude Code mod Claudictive installs with your permission. Your terminal shows them live.
- One in-game tab per Claude Code session instead of one per project.
- Answer Claude's questions from the overlay. The terminal dialog still works at your desk, and whichever you answer first wins.
- Messages that start with `/` run as Claude Code slash commands.
- In auto mode, permission prompts stay with your terminal instead of popping up in game.

### In the game

- A snapshot button in the chat adds a picture of your game screen to your message, only when you press it.
- A tab waiting for you turns amber and chimes, even while you are on another tab.
- Each tab keeps its own unsent message.
- The chat hotkey now puts the cursor in the chat so you can type right away.

### Hub and hotkeys

- Change hotkeys in the hub under Settings > Hotkeys, or from the in-game Settings panel. Hotkeys work in game only.
- With a second screen, the hub opens there during a game. <kbd>Ctrl+Alt+H</kbd> shows or hides it.
- The Connect screen also lists the Claude Code mod and the files it keeps.

## v0.8.5 (2026-10-03, dev channel only)

Approve from the pill.

- When Claude needs your approval, the pill names the action and counts down to the moment the request goes back to your terminal. An optional chime tells you.
- <kbd>Ctrl+Alt+A</kbd> approves and <kbd>Ctrl+Alt+X</kbd> denies, straight from the pill.
- When Claude stops to ask a question, the pill says so and shows the question with its options.
- Paste up to four images into the in-game chat with <kbd>Ctrl+V</kbd>.
- Messages sent while Claude is busy wait in a visible queue.
- Close your game while Claude is still working and the overlay stops that turn safely and hands the session to your terminal.

## v0.7.0 (2026-09-17)

You stay in control of your Claude Code setup.

- A consent screen lists exactly what Claudictive adds to your Claude Code setup. Nothing is written until you choose Allow.
- The overlay has its own permission mode, Ask by default. Changing modes in your terminal can no longer let an overlay request run without asking you.
- Remove integration in Settings now deletes the files Claudictive added.
- <kbd>Enter</kbd> sends, <kbd>Shift+Enter</kbd> starts a new line.

## v0.6.0 (2026-09-09)

- A Scratch tab for chatting without a project or a running session.
- The in-game ad block no longer loads on top of its placeholder or pushes the conversation off the screen.
- Closing your game releases the session, so your editor picks it straight back up.

## v0.5.1 (2026-08-14)

- Projects whose folder path contains a space no longer go missing from the tab list.
- The overlay keeps its position and size when you collapse and expand it.

## v0.5.0 (2026-08-10)

- The overlay says when no Claude Code session is running, and what to start.
- The chat box stays pinned to the bottom of the panel.

## v0.4.0 (2026-08-04)

Native Overwolf app.

- Rebuilt as a native Overwolf app: a much smaller download, a faster start, signed and distributed by Overwolf.
- The overlay now talks to the Claude Code session you already have open, instead of running a separate conversation.
- A tab per project, approvals from any project, slash command autocomplete, a read-only file viewer, a side-by-side diff viewer, and <kbd>Escape</kbd> to stop a turn.

## v0.3.0 and earlier (2026-04-25)

Closed beta.

- In-game overlay and desktop hub, session handoff back to your editor, and a live diff viewer.
- Optional usage stats and crash reports, both off by default in these versions, with paths, keys and emails removed before anything is logged or sent.
- A feedback button on every hub screen.
