# Changelog

What changed in each Claudictive release. The same notes, sometimes with more detail, are at [claudictive.com/changelog](https://claudictive.com/changelog).

Claudictive is distributed through the [Overwolf store](https://www.overwolf.com/app/claudictive-claudictive). Overwolf reviews each version before it goes live, so a version can appear here a few days before it reaches everyone.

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
