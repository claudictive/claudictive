# Claudictive

**Your Claude Code session, inside your game.**

[![Overwolf v0.9.2](https://img.shields.io/badge/Overwolf-v0.9.2-D34037)](https://www.overwolf.com/app/claudictive-claudictive)
![Windows 10+](https://img.shields.io/badge/Windows-10%2B-0078D4)
![Free](https://img.shields.io/badge/Free-2EA44F)
![Claude Code companion](https://img.shields.io/badge/Claude_Code-companion-D97757)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/tyVKNkHS75)

Claudictive is a free in-game Overwolf overlay that shows your existing Claude Code session over your game. Approve requests, answer Claude's questions and chat with Claude without alt-tabbing out of the match.

- When Claude wants to run a command, allow it with <kbd>Ctrl+Alt+A</kbd> or deny it with <kbd>Ctrl+Alt+X</kbd>.
- When Claude asks a question, pick the answer in the overlay.
- When you want to say something, open the chat with <kbd>Ctrl+Alt+V</kbd>. Your message runs in the same session, and your terminal shows it live.

It is not a separate AI and has no account of its own. It runs on Windows through Overwolf and works in the games Overwolf supports.

**Get it:** [Overwolf store](https://www.overwolf.com/app/claudictive-claudictive) · [claudictive.com](https://claudictive.com)

![A Claude Code permission request in the Claudictive overlay over a League of Legends match, with Allow and Deny buttons](assets/screenshots/1-approve.jpg)

> This repo is Claudictive's public home: docs, changelog and the issue tracker. It does not contain the app or its source code. The app is only distributed through Overwolf.

## Video

[![How to use Claude Code while gaming (without alt-tabbing)](https://i.ytimg.com/vi/PxR2sjbnLRU/hqdefault.jpg)](https://youtu.be/PxR2sjbnLRU)

[How to use Claude Code while gaming (without alt-tabbing)](https://youtu.be/PxR2sjbnLRU) on YouTube.

## Contents

- [Video](#video)
- [What it does](#what-it-does)
- [What's new in v0.9.2](#whats-new-in-v092)
- [How it works](#how-it-works)
- [Install](#install)
- [Claude Code companion plugin](#claude-code-companion-plugin)
- [Hotkeys](#hotkeys)
- [Works with](#works-with)
- [Screenshots](#screenshots)
- [FAQ](#faq)
- [Privacy](#privacy)
- [Help, bugs and ideas](#help-bugs-and-ideas)
- [License](#license)

## What it does

- **Same session, not a copy.** Claudictive attaches to the Claude Code session you already run. Same conversation, same sign-in, same context. What you send from the game runs in that open session, and your terminal shows it live.
- **Approvals in the game.** When Claude wants to run a command or edit a file, the request shows up over the game. Allow or deny it with a hotkey, without opening the chat.
- **Questions in the game.** When Claude asks you to pick an option, you pick it from the overlay. Back at your desk, you can answer in the terminal instead. Whichever you answer first wins.
- **Chat without alt-tab.** Open the chat with <kbd>Ctrl+Alt+V</kbd>, type to Claude and close it again. Messages that start with `/` run as Claude Code slash commands. For a question that needs no project, use the Quick chat tab.
- **One tab per terminal.** Each running Claude Code session gets its own tab. A tab that needs you turns amber and chimes, even while you look at another one.
- **A live board for a second screen.** The desktop hub shows one card per terminal: has a question, needs you, working or done. With a current Claude Code it also shows how full each context window is and how much of your plan you have used.
- **A summary after every game.** When the game ends, the hub lists what Claude finished while you played: tasks, files changed and commits.

## What's new in v0.9.2

- **Send now.** A message waiting in the "Queued" bar can go out right away. Press **Send now** on the bar, or <kbd>Ctrl+Enter</kbd> in the chat box. Claude reads it after its current step, or stops to read it. The button only shows when your session can take it.
- **Overlay skins.** Pick a look for the in-game overlay in all games, or give one game its own, in the in-game Settings or the hub's Settings. The first new skin is Control Room. When a game has a skin made for it, the overlay offers it once: Try it, then Keep or Undo, or No thanks. Factorio is the first game with its own skin.
- **Quick chat.** The Scratch tab is now Quick chat: a "+" tab at the end of your tabs. Ask Claude anything there, no project needed. `/new` still starts a fresh chat.
- **Live board.** The hub's Live board now shows a "Get ready to play" panel when a terminal needs an update or a restart before you play.
- **Match summaries.** After each game, the hub still shows what Claude finished while you played. New in v0.9.2: Claudictive also checks whether the game closed normally, and if it did not, offers to send a report. You choose what goes in it, and Preview shows what will be sent.

Also new: calmer game starts, with the in-game window waiting 15 seconds while the game loads (questions and approvals still show at once), and Discord links in the hub. The full list is in the [changelog](CHANGELOG.md#v092-2026-11-27).

## How it works

1. You keep using Claude Code as usual, in the terminal, an IDE or the desktop app.
2. The first time you open the Claudictive hub, it asks to connect to Claude Code. The Connect screen lists everything it will add to your Claude Code setup before it writes anything. This uses Claude Code's own hooks (`PreToolUse`, `Notification` and `UserPromptSubmit`) and a small Claude Code mod. Nothing is written until you click **Connect**.
3. When Claude needs you, the request reaches the overlay through those hooks. Your answer goes back into the same session.
4. When you close the game, the session is handed back to your terminal.

If you click **Not now** on the Connect screen, the overlay chat still works. Answering terminal approvals from the game and handing the session back need the connection.

You can undo the connection any time. See [Uninstall cleanly](docs/user-guide.md#uninstall-cleanly).

## Install

1. Get Claudictive from the [Overwolf store](https://www.overwolf.com/app/claudictive-claudictive) or [claudictive.com](https://claudictive.com). The installer comes from Overwolf. It sets up the Overwolf client if you do not have it yet, then Claudictive.
2. Open the hub and click **Connect**.
3. In any terminal, ask Claude Code to do something that uses a tool, like listing your files. The hub then says Connected.
4. Start a game. Questions, approvals and finished work show up over it.

**You need:**

- Windows 10 or later
- Claude Code installed and signed in, on the same PC. A session needs Claude Code 2.1.311 or newer to take messages from the game. If yours is older, the overlay says so and offers **Update for me**, which runs only once you allow it. The VS Code extension and the desktop app update on their own.
- A Claude plan that includes Claude Code, or an Anthropic API key

Claudictive is free and shows ads, served by Overwolf. Your Claude usage stays on your own plan or API key.

The [user guide](docs/user-guide.md) walks through setup and daily use.

## Claude Code companion plugin

This repo is also a small Claude Code plugin marketplace. The marketplace manifest is [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json), and the plugin itself lives in [`plugins/claudictive`](plugins/claudictive).

The plugin adds one command, `/claudictive:check`. It walks you through setup and confirms the overlay is connected to Claude Code. It does not install the overlay, and it does not change your Claude Code settings or hooks. The Claudictive hub still manages its own connection after you read the listed changes and click **Connect**.

To add it, run these in Claude Code:

```
/plugin marketplace add claudictive/claudictive
/plugin install claudictive@claudictive
```

Then run `/claudictive:check`. You still need the overlay from the [Overwolf store](https://www.overwolf.com/app/claudictive-claudictive).

## Hotkeys

These are the defaults. Change them in the hub under **Settings > Hotkeys**, or in Overwolf's own settings. Hotkeys work only while a game is running.

| Action | Hotkey |
|---|---|
| Show or hide the overlay | <kbd>Ctrl+Alt+G</kbd> |
| Expand or collapse the chat | <kbd>Ctrl+Alt+V</kbd> |
| Allow a request | <kbd>Ctrl+Alt+A</kbd> |
| Deny a request | <kbd>Ctrl+Alt+X</kbd> |
| Switch terminal tabs | <kbd>Ctrl+Alt+Left</kbd> / <kbd>Ctrl+Alt+Right</kbd> |
| Pick a session | <kbd>Ctrl+Alt+Down</kbd> |
| Show or hide the hub on your second screen | <kbd>Ctrl+Alt+H</kbd> |

## Works with

**Claude Code:** the CLI, the VS Code extension, the JetBrains plugin and the desktop app.

**Games:** any game Overwolf supports, including League of Legends, Valorant, Counter-Strike 2, Fortnite, Apex Legends, Dota 2, Minecraft, World of Warcraft, Overwatch 2, Marvel Rivals, Rainbow Six Siege, Rocket League and Total War: Shogun 2. See [Overwolf's supported games](https://www.overwolf.com/supported-games).

**System:** Windows only, because Overwolf is Windows only.

## Screenshots

The project names and conversations in these images are examples.

![The Claudictive chat panel open over a Counter-Strike 2 match, showing a live Claude Code conversation](assets/screenshots/2-chat.jpg)

![In-game alert cards for a Claude Code session that has a question and one that needs approval](assets/screenshots/3-question.jpg)

![The desktop hub Live board with one card per Claude Code terminal, its status, context use and plan usage](assets/screenshots/4-live-board.jpg)

![A match summary after a game listing tasks finished, files changed and commits by project](assets/screenshots/5-summary.jpg)

## FAQ

**Does it replace Claude Code?**
No. Claude Code keeps running where it always does. Claudictive is a companion to it, not a separate AI. It has no account of its own and never asks for your Claude sign-in.

**Does it work in fullscreen games?**
Yes, in games Overwolf supports. Overwolf draws the overlay inside the game, so you do not have to switch to windowed mode.

**Can I use it with several Claude Code sessions?**
Yes. Each live session gets its own tab in the overlay and its own card on the hub.

**What happens in auto mode?**
If your terminal session runs in auto mode, permission prompts stay with your terminal's auto mode instead of popping up in the game.

**Will I get banned?**
No. Overwolf's own words: ["Overwolf and all official Overwolf apps will NOT get you banned."](https://support.overwolf.com/support/solutions/articles/9000182312-overwolf-won-t-get-you-banned) Claudictive is in the official Overwolf Appstore. It does not modify game files, read game memory or automate input.

**Is it free?**
Yes. It shows ads, served by Overwolf. Your Claude usage stays on your own plan or API key, and Claudictive never charges you for it.

**Mac or Linux?**
Not yet. Overwolf is Windows only. Tell us in an [issue](../../issues/new/choose) if you want it.

**Is the app open source?**
No. This repo holds the docs, the changelog and the public issue tracker.

**Where can I download it from this repo?**
You cannot. Claudictive is only distributed through the [Overwolf store](https://www.overwolf.com/app/claudictive-claudictive) and [claudictive.com](https://claudictive.com), which links to Overwolf's installer.

More answers: [troubleshooting](docs/troubleshooting.md) and the [FAQ on claudictive.com](https://claudictive.com/#faq).

## Privacy

Your code and conversations go from your machine to Claude Code, the same way they always do. Claudictive does not talk to Anthropic itself. Usage stats and crash reports are optional. The [privacy policy](https://claudictive.com/privacy) lists exactly what is sent, when, and what Claudictive adds to your Claude Code setup.

## Help, bugs and ideas

- **Bugs and feature requests:** [open an issue](../../issues/new/choose). Please do not paste API keys, tokens, logs or private code in a public issue.
- **Logs:** send them privately from the hub with **Help > Report Bug**. Logs are scrubbed of paths and keys before they leave your PC.
- **Questions and setup help:** [Discord](https://discord.gg/tyVKNkHS75)
- **Anything else:** [claudictive.com/contact](https://claudictive.com/contact)
- **Security problems:** see [SECURITY.md](SECURITY.md). Please do not open a public issue.

Release notes: [CHANGELOG.md](CHANGELOG.md), also at [claudictive.com/changelog](https://claudictive.com/changelog).

## License

The text in this repo is licensed under [CC BY 4.0](LICENSE). The screenshots, the Claudictive name and the logo are not covered by that license; all rights reserved. The Claudictive app is not part of this repo and is not licensed here.

Claudictive is built on Overwolf. It is not endorsed by Anthropic or any game publisher. Game names are trademarks of their owners.
