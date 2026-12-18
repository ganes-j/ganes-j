# Jesse Ganes

Product leader in payments and embedded finance. I build with AI agents every day: Claude Code, Codex, and local models, under written guardrails.

VP Product, Embedded Finance at Cross River. Before that, the first product hire at Accrue, then product lead through its acquisition by Cross River in 2026. Architect by training.

## Working with agents

Most of what's public here answers one question: how do you let agents do real work without losing control of data, credentials, or quality?

| Repo | What it does |
|---|---|
| [route-sheet](https://github.com/ganes-j/route-sheet) | Routes each unit of a coding plan to Claude, Codex, or a local model at plan time, under a written security policy. Every outcome goes into an auditable ledger. |
| [dual-review](https://github.com/ganes-j/dual-review) | A local pull request reviewer. Claude and Codex review the same diff, then each tries to refute the other's findings before one review is posted. |
| [skill-forge](https://github.com/ganes-j/skill-forge) | A self-refining loop for building agent skills, designed mostly to stop you from building them. |
| [no-ai-slop](https://github.com/ganes-j/no-ai-slop) | My fork of [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) with a deterministic Claude Code hook that blocks AI-sounding writing before it is published. |

## Things I build for myself

![The vinyl box TV playing Aja: what's spinning, needle down, cover loading, now playing with personnel, up next, side complete, flip to side B](vinyl-box.gif)

![What I built on top of schuettc/now-playing](vinyl-box-flow.png)

- **Record Record** (private): my vinyl collection run like a product.
  - **Vinyl box.** I forked [schuettc/now-playing](https://github.com/schuettc/now-playing) and rebuilt it around my own records in 45 merged pull requests: a port to a PINE A64+ board, a redesigned TV screen with golden-image tests, side-end and needle-lift detection, performer credits lit for the current track, and deploys that refuse to run mid-record.
  - **Collection valuator.** Tracks what I paid for each record against Discogs market prices, for collection value and profit or loss over time.
- **Rendez** (private alpha): AI avatars that negotiate group meetups for friends in a Telegram chat, tested with simulated conversations and a scoring harness.

## Open source contributions

- [printing-press-library #1494](https://github.com/mvanhorn/printing-press-library/pull/1494): a Discogs CLI for AI agents, in Go.
- [printing-press-library #1448](https://github.com/mvanhorn/printing-press-library/pull/1448): a self-healing fix for the OpenTable CLI.
- [cli-printing-press #3556](https://github.com/mvanhorn/cli-printing-press/pull/3556): typed exit codes in the generator's live testing.
