# Treasure Trovers — Feedback Inbox

This repository is the **player feedback & bug-report inbox** for [Treasure Trovers](https://github.com/pace4747/Treasure-Trovers).

## What belongs here

- Bug reports from the in-game **FEEDBACK** modal
- Crash / performance reports
- Suggestions and balance feedback

Issues are typically created by the game (or a small proxy that holds a GitHub token). Please do **not** open pull requests here — development happens in the main game repo.

## How players submit

1. In-game: open **FEEDBACK** from the main menu or pause menu, fill title + description, submit.
2. Steam / shipped builds should go through a Cloudflare Worker proxy (no personal access token inside the game EXE). See the main repo doc: `.summer/FeedbackGitHub.md`.
3. If no API path is configured, the game can open a prefilled GitHub “new issue” URL in the browser.

## Triage labels

| Label | Use |
| --- | --- |
| `needs-triage` | New inbound; not yet reviewed |
| `from-game` | Submitted via in-game client / proxy |
| `bug` | Defect |
| `feedback` | Suggestion / balance / other |
| `crash` | Crash or severe performance |

## Related

- Game source: https://github.com/pace4747/Treasure-Trovers
