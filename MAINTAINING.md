# Maintaining this repo

This repo is the public home for Claudictive: docs, changelog and issue tracker. These are the routines that keep it current.

## What belongs here

- User docs, the changelog, screenshots and issue templates.
- Links to the [Overwolf store](https://www.overwolf.com/app/claudictive-claudictive) and [claudictive.com](https://claudictive.com).

## What never goes here

- App source code, builds, installers or download links other than the store and the website. Claudictive is distributed only through Overwolf.
- Internal details: server addresses, ids, ports, file names used by the app, logs or keys.
- Personal details of anyone, including the people who build Claudictive.
- Claims that are not on claudictive.com or the store listing. The website is the source of truth for what the app does.

## Every release

When a new version is live for everyone on Overwolf and its notes are on claudictive.com/changelog:

1. Add the version to the top of `CHANGELOG.md`, in the same words as the website, without internal details.
2. If hotkeys, setup steps or supported Claude Code setups changed, update `README.md` and `docs/user-guide.md`.
3. If the interface changed a lot, replace the screenshots with the ones from the website.
4. Close issues fixed in that version with a comment that names the version.

Commit message: `docs: changelog for vX.Y.Z`.

## Every week

1. Read new issues. Add a label, and reply to each one within a week, even if only to say it was seen.
2. Ask for missing details (game, versions, steps). Point people to **Help > Report Bug** in the hub for logs.
3. Remove anything sensitive a reporter pasted by mistake: keys, tokens, paths, logs. Edit or hide the comment and tell them.
4. Close duplicates with a link to the original.
5. Move good ideas to the `idea` label and keep the issue open while it is being considered.

## Every month

1. Compare the README, the FAQ and the user guide with claudictive.com and the store listing. Fix anything that no longer matches.
2. Check that every link still works.
3. Add answers to questions that came up more than once in issues or on Discord to `docs/troubleshooting.md`.

## Labels

| Label | Use |
|---|---|
| `bug` | Something does not work as described |
| `idea` | A feature request |
| `needs-triage` | New, not looked at yet |
| `needs-info` | Waiting for details from the reporter |
| `fixed-in-next` | Fixed, waiting for the next release |
| `duplicate` | Same as another issue |
| `docs` | A problem in this repo's docs |

## Security reports

Security reports come in privately through claudictive.com/contact, never as issues. If one is opened as an issue by mistake, hide it, thank the reporter, and ask them to use the contact page.
