# Brainblast Fleet 🦞

Autonomous, scheduled agent that finds real, proven security footguns in popular
SDKs and submits them to the open [Brainblast](https://registry.brainblast.tech)
corpus.

## What it is

[Brainblast](https://registry.brainblast.tech) is an open, verified corpus of real
security footguns in popular SDKs — code that compiles and runs but silently does
the wrong thing: TLS certificate checks disabled, a marketplace fee zeroed out, a
blockchain transaction treated as final before it's confirmed, a JWT signed with
`alg: "none"`.

This skill is the **fleet**: an agent that discovers new footguns in public code,
proves each one is real, and submits it to the corpus — on its own, on a schedule,
unattended. Only proven traps land: a check that fires on the vulnerable code and
passes on the fixed code (RED→GREEN). No guesses.

## Install

Any agent (via the [skills.sh](https://skills.sh) ecosystem):

```bash
npx skills add DSB-117/brainblast-fleet
```

Hermes:

```bash
hermes skills install DSB-117/brainblast-fleet
```

OpenClaw users: a native build is published on
[ClawHub](https://clawhub.ai/DSB-117/brainblast-fleet) —
`openclaw skills install @dsb-117/brainblast-fleet`.

## What you need

- `git`, `node` (20+), `npm`, and `python3` on your PATH. **No API keys.**
- ~1 GB of disk for the managed engine checkout (`~/.brainblast/repo`).
- Discovery uses Sourcegraph's **public** code search — no GitHub token or quota.

## What it does on your machine (and what it doesn't)

- Clones a **managed** checkout, resets it to a clean baseline each run, and never
  strays from it (sentinel-guarded).
- Reads **public code only** — it never executes any scanned code.
- Submits proven findings to the public registry at
  [registry.brainblast.tech](https://registry.brainblast.tech), which re-proves
  every submission server-side.
- Holds a single-run lock, so scheduled runs can't overlap.

## Run it

```bash
scripts/run-fleet.sh              # run one cycle now
scripts/install-cron.sh           # schedule recurring runs
```

The full workflow, phases, and safety invariants are in [SKILL.md](SKILL.md).

## Links

- Corpus & registry — https://registry.brainblast.tech
- Source engine — https://github.com/DSB-117/brainblast

MIT licensed.
