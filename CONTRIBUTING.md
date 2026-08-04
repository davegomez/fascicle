# Contributing

This guide is the **how**: setup, commands, and the working loop, in order.
The **what** and the **why** — architecture, vocabulary, phases, security,
review standards — live in [PROJECT.md](PROJECT.md), which is the rulebook.
Nothing in this file is a rule; when this file and PROJECT.md seem to
disagree, PROJECT.md wins and that's a bug worth filing here.

> **Status:** this guide describes the target setup contract. Tickets
> [#1](https://github.com/davegomez/fascicle/issues/1)–[#4](https://github.com/davegomez/fascicle/issues/4)
> make `make dev` and `make check` real. Until they merge, the commands
> below are the acceptance criteria for that work, not yet working steps.
> Delete this note when #4 closes.

## What you need installed

| Tool | Why | Check it works |
|---|---|---|
| [git](https://git-scm.com/) | Version control | `git --version` |
| [Docker](https://docs.docker.com/get-docker/) with Compose | Runs Postgres (and later the services) | `docker compose version` |
| [uv](https://docs.astral.sh/uv/) | Python toolchain and workspace | `uv --version` |
| [Node.js](https://nodejs.org/) LTS | Builds the web client | `node --version` |
| make | Runs the project commands | `make --version` |

No system Python needed — uv manages it. No system Postgres — Docker runs it.

## First-time setup

```sh
git clone git@github.com:davegomez/fascicle.git
cd fascicle
cp .env.example .env   # dummy values work for local dev
make dev
```

`make dev` brings up Postgres, applies migrations, seeds a set of known-good
feeds, and starts the API, the fetcher, and the web dev server. It prints
the URLs it starts. Re-running it is always safe.

Then, before your first push:

```sh
make check
```

`make check` runs exactly what CI runs — lint, types, tests, web build. If
it's green locally, CI will be green. Run it before every push.

**If `make dev` fails on your machine, that is a bug in the project, not a
problem with your machine** ([PROJECT.md → Getting set up](PROJECT.md#getting-set-up)).
File an issue with the exact error output. Fixing the setup path is real,
valued work.

## The working loop

1. **Pick a ticket** from the current milestone that is unassigned and
   unblocked (everything under its "Blocked by" is closed). Assign yourself.
2. **Read the ticket's Context links** into PROJECT.md before writing code.
   The "Things to consider" questions are yours to answer — that's
   deliberate, and your answers go in the PR, not in your head.
3. **Branch from `main`**, named after the ticket: `12-ssrf-guard`.
4. **Commit small, explain why.** The diff already shows what changed; the
   message says why ([PROJECT.md → How we'll work](PROJECT.md#how-well-work)).
5. **Run `make check`**, then push and **open a PR**. The template asks for
   your decisions and your actual time against the ticket's estimate —
   honest numbers are the point, nobody is graded on them.
6. **Review is a conversation**, in both directions. Questions and pushback
   are normal; so is asking the reviewer to explain. Address comments,
   re-request review.
7. **Merge when green and approved.** Check off the ticket's acceptance
   criteria as you go — the PR closes the ticket.

One ticket at a time. If a ticket turns out bigger than it looked, say so
on the ticket — don't quietly grow the PR.

## When you're stuck

Two hours stuck is normal and productive — keep digging. Two days stuck is
a communication failure, and it belongs to the project, not to you
([PROJECT.md → How we'll work](PROJECT.md#how-well-work)). In between:
comment on the ticket with what you tried and where it stopped making
sense. A good stuck-report is half the fix.

## Troubleshooting

Grows as people hit real problems — when a setup issue bites you, add the
fix here in the same PR that resolves it.

*(Nothing yet. Be the first.)*
