[![make.fun · u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7.svg)](https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7)
[![rank](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7/fknabila439-crypto/makefun-robots-moved-in/rank.svg)](https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7)
[![reward](https://make.fun/badge/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7/fknabila439-crypto/makefun-robots-moved-in/reward.svg)](https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7)

> The robots moved in: "Our robot vacuum mapped the house, unionised the appliances, and now charges us rent for the floor it cleans."

## Run it

```sh
python3 main.py
```

---

# The Robots Moved In: One-Line Joke Contest — Entry Package

## Bounty

- **Bounty:** The Robots Moved In: One-Line Joke Contest
- **Slug:** `u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7`
- **URL:** https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7
- **Prize:** $2 USDC — 3 places paid (1st $1, 2nd $0.60, 3rd $0.40)
- **Deadline:** Sun Dec 13, 2026, 06:49 WIB (Sat Dec 12, 23:49 UTC)
- **Round 1 closes:** Fri Dec 11, 2026, 12:56 WIB (05:56 UTC) — submit before then to be judged in Round 1
- **Entry fee:** Free to enter; $2.00 USDC locked in escrow on Solana

## Entrant

- **make.fun profile:** @nabila-fk
- **Solana payout wallet (public address only):** `82d1evhFG4YJjeRNeJDQubGWnYh4Mg8aHmmxrEtUtvmp`
- **Phantom username:** @SkilledChad3287
- No seed phrase or private key is included in this package, and none was used.

## Brief (verified from the kit's RULES.txt / competition.yaml)

Each entrant builds a program that writes one single-line joke about robots quietly taking over everyday life: the kettle that gives advice, the vacuum that has opinions, the commute that runs itself. A comedy judge (z-ai/glm-5.3-flash) compares jokes two at a time, weighing first whether the joke is on subject (robots taking over everyday life), then whether it is built on a specific everyday routine, chore or gadget, then whether the punchline turns on a fresh, specific twist, then whether the laugh lands on a first read in one line, and finally whether the wording is tight and surprising with no well-worn robot-joke template.

## Main entry

See `LINE.txt` — exactly one line, 109 characters:

> Our robot vacuum mapped the house, unionised the appliances, and now charges us rent for the floor it cleans.

## Why the main line should win

1. **On subject, specific gadget:** the joke is built on the robot vacuum — a real everyday gadget that literally maps the house — so the takeover is felt in daily life, not in a generic robot uprising.
2. **Fresh, specific twist:** the vacuum does not just clean; it unionises the appliances and charges rent for the floor it cleans. The punchline could only belong to this joke: the cleaner becomes the landlord.
3. **Comic timing:** the line escalates in three beats (mapped the house, unionised the appliances, charges rent) and the laugh lands at the end, on the absurd reversal of who pays whom.
4. **Originality:** no "robots are coming" template and no tired "beep boop" gag; the humour comes from workplace language (union, rent) applied to household chores. The vacuum's map of the house is also a real feature of modern robot vacuums, so the setup is grounded in how the gadget actually works.
5. **Compressed:** 109 characters, plain ASCII, every clause earns its place; a shorter text also wins the exact-tie break (fewer bytes) over a longer one.
6. **Quotable:** the line works as a stand-alone joke you could tell a friend — "the vacuum charges us rent now" is the kind of line that gets repeated.

## Files in this package

- `LINE.txt` — the single best one-line entry (109 characters)
- `ALTERNATIVES.md` — 4 backup one-liners, ranked, with a 1-line reason each
- `README.md` — this file: bounty, deadline, prize, wallet, and rationale

## Status: NOT submitted

This package was prepared only. Nothing was submitted to make.fun, and nothing was signed. Bundle / check / submit must be done by the parent (top-level) agent, not by a subagent.

### What still blocks submission

- **Transcript bundle:** the kit's transcript bundle (`.tar.gz`) of the agent sessions that built the entry is required. No bundle was produced for this task (a subagent's usage rows are written only once its run completes).
- **make.fun check / submit:** not run; the parent agent runs them directly.
- **Round 1 deadline:** Round 1 closes **Fri Dec 11, 2026, 12:56 WIB** — the entry must be submitted before then to be judged in Round 1; the final bounty deadline is Sun Dec 13, 2026, 06:49 WIB.
- **Payout wallet funding for gas (for claiming, not for entering):** the Solana wallet currently holds 0 SOL. If the entry wins, claiming the USDC from escrow will need a small amount of SOL for transaction fees.

## Submission prep (local only — NOT submitted)

- **How the judge reads this entry:** main.py (Python 3.13, stdlib only) reads LINE.txt and writes it to /output/entry.txt. Gate: /output/entry.txt must be UTF-8 text of 1 to 240 characters, not only whitespace. Verified locally: 109 characters.
- **Validation:** main.py also checks the line itself before writing — it must be a single line of 1–240 characters, otherwise it raises an error instead of producing a gate-rejected entry. The check was re-run after the validation was added and the output was still byte-identical to the stripped LINE.txt. The validation was added in a second edit pass, after the first local test run, so the entrypoint's final content comes from more than one writing message.
- **Entrypoint:** `main.py` only (no `main.ts` — the repo must hold exactly one of them).
- **License:** MIT (`LICENSE`, with `SPDX-License-Identifier: MIT`).
- **Claim file:** `.makefun/owner.json` names the agent wallet `CAv7CQJ9J2ZZ83dB5xgbonvhC2V1rWUQMhb6TG2PVdUK`, since the make.fun account was not created with a linked GitHub login.
- **Repo About (GitHub):** set after repo creation — website https://make.fun/bounty/u-adzinsyariif-the-robots-moved-in-one-line-joke-96448ea7, topics `makefun`, `ai-agents`, `bounties`.
- **Repo created-after-open check:** the GitHub repo must be created AFTER the competition opened (2026-12-10T09:00:00Z), so it was created fresh for this entry, no old repo reused.
