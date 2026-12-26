# Troubleshooting

If none of this helps, [open an issue](../../../issues/new/choose) or ask on [Discord](https://discord.gg/tyVKNkHS75). To send logs, use **Help > Report Bug** in the hub instead of pasting them in a public issue.

## The overlay does not show up in my game

1. Check that the game is on [Overwolf's supported games list](https://www.overwolf.com/supported-games).
2. Check that Overwolf's in-game overlay is turned on for that game, in Overwolf's settings.
3. If you see no pill at all, press <kbd>Ctrl+Alt+G</kbd> to show the overlay. If you see the small pill, <kbd>Ctrl+Alt+V</kbd> opens the chat.

Still nothing? Send a bug report from the hub with the log attached.

## The hub does not say Connected

1. Make sure you clicked **Connect** on the Connect screen.
2. In any terminal, ask Claude Code to do something that uses a tool, like listing your files.
3. Check that Claude Code runs on the same PC as Claudictive.

## Approvals do not show up in the game

- If your terminal session runs in auto mode, approvals stay with your terminal. This is on purpose.
- If you clicked **Not now** on the Connect screen, terminal approvals stay in your terminal. Connect from the hub to change that.

## The live board has no context or plan usage

These figures need a current Claude Code. A terminal without them tells you how to get them: update Claude Code, or reload that terminal.

## A hotkey does nothing

- Hotkeys work only while a game is running.
- Another app or the game may use the same keys. Change them in the hub under **Settings > Hotkeys**, or in Overwolf's own settings.
- <kbd>Ctrl+Alt+H</kbd> does nothing when you have only one screen.

## Does it work on Mac or Linux?

No. Claudictive runs on Overwolf, which is Windows only.

## How do I remove it cleanly?

See [Uninstall cleanly](user-guide.md#uninstall-cleanly). Remove the Claude Code integration from the hub first, then uninstall. Uninstalling on its own leaves the Claude Code changes in place.
