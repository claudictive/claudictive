# Claudictive user guide

A short guide to setting up Claudictive and using it in a game. For problems, see [troubleshooting](troubleshooting.md).

## Before you start

You need:

- Windows 10 or later
- Claude Code installed and signed in on the same PC (2.1.311 or newer to send messages from the game): the CLI, the VS Code extension, the JetBrains plugin or the desktop app
- A Claude plan that includes Claude Code, or an Anthropic API key

Claudictive does not have its own account and never asks for your Claude sign-in.

## 1. Install

Get Claudictive from the [Overwolf store](https://www.overwolf.com/app/claudictive-claudictive) or from [claudictive.com](https://claudictive.com). The installer comes from Overwolf. If you do not have the Overwolf client yet, it installs that first, then Claudictive.

## 2. Connect to Claude Code

Open the Claudictive hub. The Connect screen lists everything Claudictive will add to your Claude Code setup, before it writes anything. It uses Claude Code's own hooks and a small Claude Code mod.

- Click **Connect**. You can then answer terminal approvals from the game, and your session is handed back to your terminal after a game.
- Click **Not now** to skip. The overlay chat still works, but terminal approvals stay in your terminal.

You can remove the connection later from the hub's Settings. See [Uninstall cleanly](#uninstall-cleanly).

## 3. Check that it is connected

In any terminal, ask Claude Code to do something that uses a tool, like listing your files. The hub then says Connected.

## 4. Play

Start a game that Overwolf supports. Claudictive shows a small pill in the game. It stays out of the way until you need it, and clicks pass through it to the game.

| Action | Default hotkey |
|---|---|
| Show or hide the overlay | <kbd>Ctrl+Alt+G</kbd> |
| Expand or collapse the chat | <kbd>Ctrl+Alt+V</kbd> |
| Allow a request | <kbd>Ctrl+Alt+A</kbd> |
| Deny a request | <kbd>Ctrl+Alt+X</kbd> |
| Switch terminal tabs | <kbd>Ctrl+Alt+Left</kbd> / <kbd>Ctrl+Alt+Right</kbd> |
| Pick a session | <kbd>Ctrl+Alt+Down</kbd> |
| Show or hide the hub on your second screen | <kbd>Ctrl+Alt+H</kbd> |

Hotkeys work only while a game is running. To change them, open the hub and go to **Settings > Hotkeys**, or use Overwolf's own settings.

## Approvals

When Claude wants to run a command or edit a file, the pill turns amber and names the action. An optional chime tells you, and you can mute it.

- Press <kbd>Ctrl+Alt+A</kbd> to allow or <kbd>Ctrl+Alt+X</kbd> to deny.
- If you do not answer in time, the request goes back to your terminal.
- If your terminal session runs in auto mode, approvals stay with your terminal and do not pop up in the game.

## Questions

When Claude stops to ask you something, the pill says Claude has a question. Open it to see the question and its options, and pick one. You can also answer in the terminal. Whichever you answer first wins.

## Chat

Press <kbd>Ctrl+Alt+V</kbd> to open the chat with the cursor ready. Your message runs in your open Claude Code session, and your terminal shows it live.

- <kbd>Enter</kbd> sends. <kbd>Shift+Enter</kbd> starts a new line.
- Messages that start with `/` run as Claude Code slash commands.
- If Claude is busy, your message waits in a queue and goes when the current turn ends.
- Paste images with <kbd>Ctrl+V</kbd>, or use the snapshot button to add a picture of your game screen. The snapshot is taken only when you press the button.
- Press <kbd>Escape</kbd> to stop a turn.

## Tabs

Each running Claude Code session gets its own tab. A dot on each tab shows what it is doing: green while Claude works, orange when it needs you, and a check when it just finished. Each tab keeps its own unsent message when you switch.

## The hub on a second screen

If you have a second screen, the hub opens there during a game. <kbd>Ctrl+Alt+H</kbd> shows or hides it.

The Live board has one card per Claude Code terminal: whether it has a question, needs you, is working or is done, and what it is doing now. With a current Claude Code, each card also shows how full the context window is, and the board shows how much of your plan's 5-hour and weekly usage you have used. Raw commands are never shown on the board, only Claude's own description, because a second screen can end up on stream.

## After the game

When the game ends, a match summary shows what Claude finished while you played: tasks, files changed, commits and time by project. Your last 30 summaries stay on your PC and are never sent anywhere.

If you close the game while Claude is still working, Claudictive stops that turn safely and hands the session back to your terminal.

## Uninstall cleanly

Do these in order:

1. Open the hub, go to **Settings > Privacy & Data** and click **Remove Claude Code integration**. This reverses most of what Claudictive added to your Claude Code setup. The [privacy policy](https://claudictive.com/privacy) lists the few leftovers.
2. Then uninstall Claudictive from Overwolf.

Uninstalling on its own leaves the Claude Code changes in place. The [privacy policy](https://claudictive.com/privacy) lists each change and anything you may want to delete by hand.

## Privacy

What leaves your PC, and when, is in the [privacy policy](https://claudictive.com/privacy).
