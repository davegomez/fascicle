# Fascicle

**A self-hosted feed aggregator.**

*A fascicle is one installment of a work published in parts — the unit a serialized book arrives in. Which is what a feed is: a work that arrives in pieces, indefinitely.*

---

## Why this project

The open web still publishes. Blogs, news sites, research groups, changelogs — nearly all of them emit RSS or Atom, quietly, without asking anyone's permission. What died in 2013 wasn't the format. It was Google Reader, and with it the assumption that someone else would host your reading for you.

Fascicle is a server that fetches those feeds, stores them, and serves them back to you. You own the data. You own the machine.

That's the pitch to a user. Here's the pitch to whoever builds it:

**This is a deceptively hard system, and every hard part is hard for an interesting reason.**

The naive version is a hundred lines: fetch a URL, parse XML, insert rows. It works for eight feeds and falls apart at eight hundred. What breaks it isn't scale in the abstract — it's that the web is a hostile, badly-behaved place, and a feed reader is a program whose entire job is to consume input from strangers.

Consider what actually happens in production:

- A feed advertises hourly updates and posts twice a year. Another posts forty times a day. Polling both on the same schedule is either wasteful or useless.
- The same entry appears in three feeds you subscribe to, with three different GUIDs, two different titles, and one truncated body.
- A publisher regenerates their `<guid>` values on every request, so every fetch looks like a hundred brand-new entries.
- A server returns `200 OK` with an HTML error page in the body. Your XML parser is now very confused.
- Four hundred of your feeds are hosted on the same CDN, which will start returning `429` if you fetch them in parallel.
- A feed's XML is malformed in a way that `lxml` rejects and every browser silently accepts.
- A feed's body contains `<script>` tags, and you are about to render it in a browser.

Every one of those is a real bug you will hit, diagnose, and fix — though not all of them inside the MVP. Recognising the same entry *across* different feeds is deliberately deferred to the backlog, and *MVP scope* says so; the version in the MVP deduplicates within a single feed, which is where most of the difficulty already lives. That is the curriculum. Not a tutorial's version of a problem — the actual problem, with the actual sharp edges, in a domain small enough that you can hold the whole thing in your head.

---

## What we're building

A backend service with three components:

1. **An API server** — authentication, subscriptions, entries, entry state, search.
2. **A fetcher** — a separate process that polls feeds on adaptive schedules, parses them, and stores what it finds.
3. **A web client** — enough to read your feeds in a browser, and no more.

The centre of gravity is the fetcher and the database. The API server is a thin layer over well-designed queries. The web client is deliberately the least interesting part of the system, and if it stops being that, the project has drifted.

---

## Vocabulary

Written before the first migration, because inconsistent nouns become inconsistent tables and inconsistent endpoints. These words mean exactly this, in code, in the schema, in commit messages, and in conversation.

| Term | Meaning |
|---|---|
| **Feed** | A remote document at a URL. Global and shared — two users subscribed to the same URL share one `feeds` row, and we fetch it once. |
| **Subscription** | One user's relationship to a feed. Owns the custom title and the folder placement. Unsubscribing deletes a subscription, never a feed. |
| **Entry** | One published unit within a feed. Global and shared. Never "item", never "article", never "post" — those words appear in the specs we parse, not in our code. |
| **Entry state** | One user's read/starred status for one entry. The only per-user record of an entry. |
| **Fetch** | A single HTTP request to a feed URL. Produces exactly one `fetch_log` row, success or failure. |
| **Poll** | The scheduled decision to consider fetching a feed. A poll may not produce a fetch — rate limiting or backoff can defer it. |
| **Folder** | A user-owned grouping of subscriptions. Not "tag", not "category". Feeds publish categories; we have folders, and they are ours. |
| **Dead feed** | A feed whose consecutive failures crossed the threshold. Polling stops; the user is told. |
| **GUID** | The publisher's claimed unique identifier for an entry. Untrusted by definition. |
| **Content hash** | Our own fingerprint of an entry's title, body, and URL. The deduplication fallback when GUIDs lie — and, because the URL is one of the inputs, the reason a tracking parameter appended to every link defeats it. |

If you need a word that isn't here, add it here in the same PR that introduces it.

---

## MVP scope

The MVP is the smallest version that is genuinely useful to a real person reading real feeds every day. Not a demo. Something we run.

### Feeds and subscriptions

- Add a feed by URL
- Feed autodiscovery — paste a site URL, find its feed via `<link rel="alternate">`. This request is not a *fetch* as defined above: it targets a site, not a feed, and writes no `fetch_log` row. It gets the same SSRF and resource controls regardless
- Unsubscribe
- Organize subscriptions into folders (nested)
- Set a custom title on a subscription, leaving the feed's published title untouched
- OPML import and export — non-negotiable; it's how users arrive and how they leave, and a reader that traps your subscriptions doesn't deserve them

### Fetching

- Poll feeds on a per-feed adaptive schedule
- Conditional requests via `ETag` and `Last-Modified`, handling `304 Not Modified` correctly
- Parse RSS 2.0, Atom, and JSON Feed
- Tolerate malformed XML rather than crashing on it
- Deduplicate entries within a feed
- Per-domain rate limiting
- Exponential backoff on repeated failures
- Mark a feed dead after sustained failure, and tell the user

### Reading

- List entries: all, by feed, by folder, unread-only, starred
- Mark read and unread, individually and in bulk
- Star and unstar
- Full-text search across entry titles and content
- Chronological ordering with stable pagination

### Accounts

- Registration and login
- Session-based auth for the web client
- API tokens for programmatic clients
- Complete data isolation between users

### Operations

- Structured logs
- A health endpoint
- A feed-health view: what's failing, how often, and why
- Runs under Docker Compose with one command
- A backup and restore path that someone has actually run — "you own your data" is a claim about durability, not just about hosting

### Which phase delivers what

Every capability above lands somewhere. A commitment with no phase attached is a commitment nobody is going to keep.

| Capability | Phase |
|---|---|
| Add a feed by URL, list entries, mark read and unread | 1 |
| Runs under Docker Compose with one command, CI on every PR | 1, maintained from then on |
| Autodiscovery, unsubscribe, nested folders, custom subscription titles | 2 |
| OPML import and export | 2 |
| Conditional requests, all three formats, malformed-feed tolerance, deduplication, adaptive polling, backoff, dead feeds | 2 |
| Starring, bulk read and unread, full-text search, stable pagination | 2 |
| Per-domain rate limiting | 3 |
| Registration, login, sessions, API tokens, data isolation | 4 |
| Structured logs, health endpoint, feed-health view, backup and restore | 5 |

### Explicitly not in the MVP

Google Reader API compatibility. Cross-feed deduplication. Full-content extraction for truncated feeds. Filtering rules. Recommendations. Sharing and social features. Mobile apps. Read-it-later integration. Podcast handling. Anything involving an LLM.

Several of these are interesting — Reader API compatibility especially, for reasons *After the MVP* goes into. All of them come after the MVP is finished and running. The MVP's job is to be finished.

---

## Architecture

```mermaid
flowchart TB
    web["Web client<br/>Vue + TS"]
    api["API server<br/>FastAPI"]
    db[("PostgreSQL<br/>data + job queue — SKIP LOCKED")]
    fetcher["Fetcher<br/>worker pool"]
    internet(["the open web"])

    web -->|"REST, typed from OpenAPI"| api
    api --> db
    fetcher --> db
    fetcher --> internet
```

**Two processes, one database.** The API server and the fetcher deploy independently, scale independently, and crash independently. The fetcher does not import the API server. They communicate only through Postgres.

That boundary is architectural, not conventional. It's much harder to accidentally couple two processes than two modules, and the discipline it enforces — every cross-component interaction is an explicit, inspectable row in a table — is one of the more valuable habits this project will build.

**Postgres is the queue.** Not Redis, not RabbitMQ, not Celery. The scheduler query is:

```sql
SELECT * FROM feeds
WHERE status = 'active'
  AND next_poll_at <= now()
ORDER BY next_poll_at
FOR UPDATE SKIP LOCKED
LIMIT 50;
```

That single statement is a working job queue with atomic claim semantics. Building on it means we implement visibility timeouts, retry logic, and idempotency ourselves — which is precisely how you come to understand why real queue systems have those features. Swapping in a dedicated broker later becomes a deliberate exercise with a measurable justification, rather than a default we never questioned.

### Data model sketch

```
feeds            url, title, etag, last_modified, poll_interval,
                 next_poll_at, consecutive_failures, status
entries          feed_id, guid, url, title, content, author,
                 published_at, fetched_at, content_hash
users            email, password_hash, created_at
subscriptions    user_id, feed_id, folder_id, custom_title
folders          user_id, name, parent_id
entry_states     user_id, entry_id, read_at, starred_at
fetch_log        feed_id, status, duration_ms, bytes, error, at
sessions         user_id, token_hash, expires_at, revoked_at
api_tokens       user_id, token_hash, name, last_used_at
```

This is the target shape, not Phase 1's. Phases 1 to 3 run with a single hardcoded user and no `users` table at all; Phase 4 is where `user_id` genuinely gets threaded through everything, and that refactor being uncomfortable is the reason for doing it late rather than an argument against it.

Some things worth noticing before anyone writes a migration:

**`entry_states` is the hot table.** One row per user per entry. A thousand feeds averaging five entries a day is roughly 1.8 million entries a year, and that multiplies by user count. Is row-per-state the right model? The alternatives — a high-water-mark timestamp, a bitmap, a partitioned table — each trade something away. There's no clean answer, and arguing it out with real numbers is the single best schema conversation in this project.

**`folders.parent_id` is an adjacency list**, which means querying a folder tree requires a recursive CTE. Materialized path and `ltree` are the alternatives. Pick one deliberately.

**`entries` deduplication** looks like a unique constraint on `(feed_id, guid)`. That handles the common case and fails on publishers who regenerate GUIDs. `content_hash` is the fallback, and it fails on feeds that append a tracking parameter to every URL. Neither is sufficient. This is a genuinely open problem in feed readers, and the compromise we choose should be written down.

**`fetch_log` is immutable within its retention window** — rows are inserted, never updated, and eventually aged out — and it will become the largest table by row count. It's also where every operational question gets answered: which feeds are slow, which are failing, how much bandwidth conditional requests actually saved us. Time-series indexing and retention policy both become real concerns.

---

## Security

A feed reader is an unusual piece of software: its core loop is *fetch a URL a stranger gave you, parse it with an untrusted parser, and render the result in a browser*. Every stage of that sentence is an attack surface. This section is not a Phase 5 concern — retrofitting it means auditing every fetch and every render path, so it lands in Phase 1 and grows with the system.

### The fetcher is an SSRF engine by design

A user pastes a URL and our server requests it. Without controls, that user can make our server request `http://169.254.169.254/latest/meta-data/` (cloud credentials), `http://localhost:5432` (our own database), or anything else reachable from inside our network but not from theirs.

Required before the first user-supplied URL is fetched:

- **Scheme allowlist.** `http` and `https` only. Not `file:`, `gopher:`, `ftp:`, `data:`.
- **Resolve, then validate, then connect.** Resolve the hostname, check *every* returned address against a blocklist — loopback, RFC 1918, link-local (`169.254.0.0/16`, `fe80::/10`), CGNAT (`100.64.0.0/10`), IPv6 ULA (`fc00::/7`), `::1`, and IPv4-mapped IPv6 — and reject if any match.
- **Handle redirects manually.** Disable automatic following. Validate each hop with the same rules, cap the chain at five. A permitted URL redirecting to `127.0.0.1` is the most common bypass.
- **Known gap: DNS rebinding.** Between our validation lookup and the connection, the DNS answer can change. Closing it means pinning the validated IP and passing the hostname in the `Host` header. Decide in Phase 2 whether we do this or accept the risk; write down which.

### Resource limits on every fetch

Strangers control the response. Assume it is hostile.

- Connect, read, and total-request timeouts, all set explicitly. `httpx` defaults are not a policy.
- Maximum response size, enforced while streaming, not after. A feed that never stops sending is a feed that fills the disk.
- Maximum *decompressed* size and a compression ratio ceiling. A 10 KB gzip response can expand to a gigabyte.
- These limits are configuration, not constants. Real feeds will surprise us and the numbers will need tuning.

### XML parsing is remote code's favourite door

- Entity resolution off, external DTD fetching off, network access off in the parser. In `lxml`: `resolve_entities=False`, `no_network=True`, `huge_tree=False`.
- Entity expansion limits, or the billion-laughs attack turns one small document into all of our memory.
- `feedparser` has its own sanitization behaviour. Verify what it does rather than assuming — and pin the version, because that behaviour has changed across releases.

### Entry content is attacker-controlled HTML

This is the one people miss. We store HTML written by strangers and render it in an authenticated browser session. Untouched, that is stored XSS with a scheduled delivery mechanism.

- **Sanitize server-side, on the way out.** Store the original bytes so a policy change doesn't require reprocessing history, and sanitize when serving. Use `nh3` — it wraps Rust's `ammonia` and is maintained; `bleach` is deprecated.
- Allowlist tags and attributes. Never blocklist — you will lose that race.
- Strip `<script>`, `<style>`, `<iframe>`, every `on*` handler, and `javascript:` URLs.
- Add `rel="noopener noreferrer"` to outbound links.
- Serve a Content-Security-Policy header from the web client that would make an injected script fail even if sanitization did.
- Remote images in entries are tracking pixels that report our users' reading habits to publishers. An image proxy fixes it and is post-MVP; note the exposure now.

### Accounts (Phase 4)

- **Argon2id** for password hashing, via `argon2-cffi`. Not bcrypt, not SHA-anything, never a hand-rolled scheme.
- Session tokens: 256 bits from `secrets.token_urlsafe`, stored hashed, compared in constant time.
- Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax`.
- API tokens stored hashed. SHA-256 is sufficient here — they're high-entropy random values, not passwords.
- Rate-limit login and registration.
- **Data isolation is a test, not an intention.** One test asserts that user A's queries cannot return user B's rows, and it runs on every PR.

### Logs and secrets

- **Feed URLs frequently contain credentials.** Private feeds from GitHub, Slack, and calendar services put tokens in query strings. Redact query strings before a URL reaches a log line.
- Never log passwords, session tokens, API tokens, or password reset values — not even at DEBUG.
- Secrets come from the environment. `.env` is gitignored, `.env.example` is committed with dummy values.

---

## Stack

| Layer | Choice |
|---|---|
| Language | Python 3.12+ |
| API | FastAPI + Pydantic v2 |
| Database | PostgreSQL 16 |
| Database driver | asyncpg |
| Data access | SQLAlchemy 2.x async (ORM + Core) |
| Migrations | Alembic |
| HTTP client | httpx |
| Feed parsing | feedparser, with lxml where we need control |
| HTML sanitization | nh3 |
| Password hashing | argon2-cffi |
| Tests | pytest + pytest-asyncio, against a real Postgres |
| Tooling | uv, ruff, mypy |
| Frontend | Vite + Vue 3 + TypeScript |
| Deployment | Docker Compose |

A few of these are deliberate rather than defaults.

**Not Django.** Django would hand us authentication, an admin panel, and an ORM for free. That's exactly the problem — those are the parts we want to build, because building them is how you learn what they do.

**SQLAlchemy Core, not just the ORM.** The ORM is fine for straightforward CRUD. But recursive CTEs, window functions, `SKIP LOCKED`, and partial indexes are the interesting parts of this project, and an abstraction that makes them awkward will quietly push us toward worse schema decisions. Convention: ORM for simple reads and writes, drop to Core or raw SQL for anything with a real query plan. Know which one you're using and why.

**`mypy` from the first commit.** Python's type system is optional, which means it's a discipline rather than a guarantee. Retrofitting types onto an untyped codebase is genuinely miserable; starting typed costs almost nothing. This is the highest-leverage habit available to us on this stack.

**Vue rather than React.** React is the default choice in this space, which is most of the argument against it here. The client is the least demanding part of the system and the part with the lowest cost of being slow at, which makes it the right place to work in something unfamiliar rather than the wrong one. Nothing on the backend notices: the generated API types are plain TypeScript and framework-agnostic.

**Generated frontend client.** FastAPI emits an OpenAPI schema; `openapi-typescript` turns it into TypeScript types. A breaking change to a backend endpoint becomes a compile error in the frontend. API design decisions acquire immediate, visible consequences — which is the fastest way to develop judgment about them.

---

## Conventions

Boring, decided once, never argued about again in review.

### Schema

- **`timestamptz` everywhere, UTC always.** Never bare `timestamp`. There is no valid use of a naive datetime in this system.
- **`bigint` identity primary keys.** `entries`, `entry_states`, and `fetch_log` will outgrow `int`. Authorization is enforced at the query layer, so sequential IDs are acceptable; revisit if we ever build public share links.
- **`snake_case`, plural table names.** Timestamps end in `_at`, foreign keys end in `_id`, booleans read as assertions (`is_dead`, not `dead_flag`).
- **`NOT NULL` is the default.** A nullable column is a decision, and the PR says why.
- **Every foreign key gets an index.** Postgres does not create one for you, and the missing index is always found in production.
- **`entries.content` has a size ceiling.** The fetch limits in the security section cap the whole document; they do not cap one entry inside a document that is otherwise well behaved. Truncate at a configured length, record that truncation happened rather than doing it silently, and keep the ceiling in configuration — full-content feeds are legitimate and the right number is empirical. This is the one place where *store the original bytes* has a ceiling, and the ceiling is deliberate: sanitization policy can be replayed over stored content, but nothing can recover bytes that were never stored.
- **One migration per PR.** Alembic's autogenerate output is a first draft — read it, edit it, and check the downgrade path exists.

### Dates and encodings, because feeds lie

- `published_at` is nullable. Plenty of feeds omit dates entirely; sort falls back to `fetched_at`.
- A `published_at` more than a day in the future is wrong. Clamp it to `fetched_at` and log the original.
- Encoding resolution order: HTTP `Content-Type` charset, then the XML declaration, then a BOM, then detection, then decode with replacement. Never raise. A feed with three mojibake characters is still a feed worth reading.

### Code

- `ruff` and `mypy --strict` pass. A `# type: ignore` carries a comment explaining why.
- Public functions have type annotations. Private helpers should too, but we won't die on that hill.
- Tests live beside the thing they test. Real Postgres, no mocking the database.

### Test corpus

`apps/fetcher/tests/corpus/` holds real, broken, in-the-wild feed documents — one file per pathology, named after the bug it caused, with a comment naming the publisher. When a feed breaks the parser, the fix arrives with that feed in the corpus. Over time this becomes a catalogue of every way the web has lied to us, which is a genuinely useful artifact and the closest thing this project has to a moat.

### A PR is done when

- CI is green: `ruff`, `mypy`, `pytest`.
- New behaviour has a test. A bug fix has a test that fails without the fix.
- Migrations are reviewed as carefully as code.
- The description says *why*, and links the issue.
- No commented-out code, no `print`, no stray `TODO` without a name attached.

---

## Phases

Each phase ends with something that works. No phase is refactoring for its own sake.

The estimates attached to each phase are estimates, not deadlines. There is no customer and no launch date. They are written down anyway, because planning work you have never done before, being wrong about it, and understanding why is a large part of what this project is for. A phase that runs to double its estimate is a result rather than a failure, provided someone records which assumption broke. Revise them in the open, in the same PR that proves them wrong.

They assume roughly two implementation-days per week in total, worked in evenings and weekends. That basis is stated because an estimate without one is a number, not an estimate — at half the capacity the calendar doubles, and nothing else about the plan changes.

Summed, the five phases come to nineteen to twenty-five weeks. That is where the six-month horizon at the end of this document comes from, and the two figures are expected to stay reconciled: a phase estimate that moves and a headline that doesn't is how plans quietly stop being true. At the top of the range there is about a week of slack against six months, which is worth knowing before anything slips.

### Phase 1 — Make it work

Fetch, parse, store, read. Sequential — one feed at a time, no concurrency — one hardcoded user, no auth. A web page that lists entries.

Sequential is not the same as synchronous. The stack is async from the first commit (see *Decided*); Phase 1 simply never runs two fetches at once.

The fetcher is a CLI: `python -m fascicle.fetcher poll` considers every feed that's due, performs the fetches that are permitted, and exits. In Compose it runs under a loop that sleeps between passes. Not cron, not a scheduler library — the point is that the scheduling logic is ours and visible.

Two things that look like Phase 5 work belong here, because both are cheap now and expensive later: **CI from the first commit** (ruff, mypy, pytest on every PR — an afternoon now, a week of arguing later), and the **SSRF, resource-limit, XML, and sanitization controls** from the security section. The very first feature is "the server fetches a URL a user typed", and that is exactly the feature that needs those controls.

The order of the work matters, because it keeps the security controls attached to the feature that creates the need for them instead of arriving later as a chore:

1. Repository, tooling, CI, and a `make dev` that starts Postgres and applies an empty migration. Nothing works yet, but the pipeline that will tell you when something stops working already exists.
2. Fetch and parse a **hardcoded** list of feed URLs and store the entries. No user input yet, so there is no SSRF surface — but the bytes are still a stranger's, so the resource limits and the hardened XML parser land here, in this step, not later.
3. Serve those entries over the API and render them in a browser. Sanitize on the way out and set the Content-Security-Policy header — the first entry ever rendered is already attacker-controlled HTML.
4. Accept a feed URL from a user. This is the commit that needs the SSRF controls, and it does not merge without them.

Steps 1 to 3 are the working artifact. Step 4 is what makes it safe to show anyone.

**Estimate: three to four weeks.** Steps 1 to 3 alone suggest two, and step 4 is most of the difference. Momentum at the start of a project is worth more than architecture, and there is nothing more demoralizing than a month of setup with nothing to look at — which is exactly why the first three steps come first and are deliberately unambitious. Not a good artifact. A working one.

**Done when:** you can subscribe by feed URL and read its entries in a browser, CI is green on every PR, an oversized or gzip-bombed response is refused mid-stream, an XML document declaring an external entity parses without fetching it, an entry containing `<script>` renders inert, and a feed URL pointing at `localhost` is rejected.

### Phase 2 — Make it correct

Conditional requests. Real GUID handling. Malformed-feed tolerance. Adaptive polling intervals. Failure backoff. OPML import and export. Also the rest of the reading surface, which is straightforward next to all of that: folders, autodiscovery, unsubscribe, custom subscription titles, starring, bulk read and unread, full-text search, and stable pagination.

This phase is where the domain reveals its actual difficulty. Phase 1 works on the ten feeds we tested with; Phase 2 works on the four hundred feeds a real user has, including the broken ones. Expect this to take longer than Phase 1 despite producing less visible change.

**Estimate: eight to ten weeks.** By a distance the longest phase in the project, and the one most likely to be underestimated, because the correctness half is bounded by how badly the web is broken rather than by how much code it takes.

**Done when:** you can import a real OPML file with hundreds of feeds, all three formats parse, a feed that fails repeatedly stops being polled and says so, and the fetcher survives a week of polling the rest unattended.

### Phase 3 — Make it concurrent

Extract the fetcher into a worker pool. Introduce the Postgres queue. Per-domain rate limiting. Retry semantics and idempotency.

We start Phase 1 sequential specifically so this phase has weight: five hundred feeds fetched one at a time takes minutes, and the same work concurrently takes seconds. Feeling that difference is worth more than reading about it. Async Python has real footguns — a blocking call in an event loop, a CPU-bound parse stalling every coroutine — and hitting them in a codebase you already understand is the best possible time to hit them.

**Estimate: three to four weeks.** Less than Phase 2, because the database layer is already async and this phase adds concurrency to it rather than converting it.

**Done when:** a full poll cycle over every active feed completes in under a minute, no single domain sees more than a configured number of *concurrent* requests, and no single domain exceeds a configured number of requests per unit time. Those are two different limits and both are needed — a queue of one-at-a-time requests hammering the same host at full speed is still abuse.

### Phase 4 — Make it multi-user

Registration, login, sessions, API tokens. Per-user data isolation enforced at the query layer.

Deliberately late. Threading `user_id` through an existing schema is a refactor you feel in your hands, and it teaches why multi-tenancy is a design constraint rather than a feature. Everyone should do this once. Better here than on something that matters.

**Estimate: three to four weeks.** Authentication itself is a week; the rest is the refactor and the isolation tests that prove it worked.

**Done when:** multiple accounts coexist on one instance, no account can reach another's subscriptions, folders, entry states, sessions, or API tokens through any endpoint, and a test proves it for each of them.

### Phase 5 — Make it observable

Structured logging without PII. Metrics on fetch latency, failure rates, bandwidth saved by conditional requests. A feed-health dashboard. Retention policy for `fetch_log`.

This phase answers the question "why do we log things" with evidence rather than assertion, because by now there will be an incident to investigate.

**Estimate: two to three weeks.** The shortest phase, and the only one whose scope is genuinely under our control rather than dictated by other people's servers.

**Done when:** a feed stops updating and you can determine why without opening a Python shell.

### After the MVP

The backlog, in rough order of interest: Google Reader API compatibility, full-content extraction for truncated feeds, an image proxy, cross-feed deduplication, filtering rules, user-configurable per-feed retention policies.

Reader API compatibility deserves a note, since it was cut from the MVP rather than from the plan. When Reader shut down, its HTTP API had already been reverse-engineered by client developers and became a de facto standard — Miniflux, FreshRSS, and Tiny Tiny RSS all implement it. A server that speaks it inherits a mature ecosystem of mobile clients for free.

It's the most valuable item on this list and the most instructive, because implementing a contract we did not design, cannot change, and which is only partially documented is what a large share of professional backend work actually looks like. It's out of the MVP because it would front-load that difficulty onto a codebase that doesn't exist yet, not because it isn't worth doing.

---

## How we'll work

**One repository, monorepo layout.** A `uv` workspace with three Python members and one frontend:

| Directory | Import path | Contents |
|---|---|---|
| `apps/api` | `fascicle.api` | The FastAPI application |
| `apps/fetcher` | `fascicle.fetcher` | The polling CLI, and from Phase 3 the worker pool |
| `apps/web` | — | Vite + Vue 3 + TypeScript |
| `packages/shared` | `fascicle.shared` | SQLAlchemy models, Alembic migrations, configuration, session setup, and the URL validation and sanitization helpers both processes need |

`packages/shared` is Python. The web client shares no source with the backend — its API types are generated from the OpenAPI schema into `apps/web` by `openapi-typescript`, so there is nothing to put in `packages/` on its behalf. Separate deployables, shared tooling, one place to look.

Migrations live beside the models in `packages/shared`, and exactly one thing applies them: `make dev` locally, an explicit step in deployment. Neither process migrates on startup. Two processes racing to migrate the same database on boot is a poor choice of first incident.

**Everything goes through a pull request.** Including mine. A PR is not a formality — it's where design conversations happen with concrete code to point at. Review comments are the norm, in both directions.

**Small commits, real messages.** "fix bug" tells a future reader nothing. The commit message explains why, because the diff already explains what.

**Tests document behavior.** When we hit a malformed feed that breaks the parser, the fix comes with a test containing that exact feed.

**Rotate at phase boundaries.** There are two natural halves — fetcher and parser on one side, API and query layer on the other. Whenever more than one person is active, swap halves at each boundary: whoever spent a phase on parsing takes the API next. Nobody becomes the only person who understands a component.

The web client is not a third half. It stays small on purpose, and whoever needs a screen in order to see their own work builds that screen. If it ever grows enough to need someone's full attention, that is precisely the drift *What we're building* warns about, and the right response is to cut the client back.

**Ask early.** Two hours stuck is normal and productive. Two days stuck is a communication failure, and it belongs to the project rather than to the person.

### Getting set up

Day one is `git clone`, then `make dev`. That command brings up Postgres, applies migrations, seeds a set of known-good feeds, and starts the API, the fetcher, and the Vite dev server. `make check` runs everything CI runs, so you find out locally instead of in review.

If `make dev` doesn't work on your machine, that's a bug in the project, not a problem with your machine. File it. The setup path is the first thing every future contributor touches and it stays working.

### Roles

I'm the architect and reviewer, not the implementer. I'll own schema review, PR review, and unblocking. I will deliberately not write the hard parts — the hard parts are the point.

---

## Open source

The repository will be public from day one, under the **GNU Affero General Public License v3.0** (`AGPL-3.0-only`).

Public because public repositories change behavior. Commit messages get written properly. READMEs get maintained. Code review gets taken seriously. The maintainability half of good engineering is the half that quietly evaporates when nobody outside the room can see the work.

AGPL because this is server software. A permissive licence lets someone run a hosted fork with improvements we never see; the AGPL's network clause means anyone serving Fascicle to others shares their changes back. If reciprocity ever matters less than adoption, relicensing to MIT stays possible — but not unilaterally. Contributors own the copyright in their own commits, so a relicense needs every contributor's agreement. With a handful of people that is an email. It stops being an email once there are strangers in the log, which is the real argument for deciding before the project gets popular rather than after. The reverse direction, MIT to AGPL, is not available at all.

There's also a practical upside: anyone who works on this ends up with a substantial, real, publicly visible codebase with their commits in it. That's worth considerably more than a portfolio of tutorials.

A `CONTRIBUTING.md` exists, but it carries mechanics only — environment setup, the commands, the working loop, written as steps for someone new to the project. It restates no rules: every rule those files traditionally carry — the conventions, the definition of a finished PR, the vocabulary discipline — lives in this document alone, and `CONTRIBUTING.md` links here rather than copying, because a second copy of a rule is a second place for it to drift. An earlier version of this document rejected a separate contributing file outright; the distinction that changed the decision is that a how-to and a rulebook are different documents, and only one of them holds rules. There is still no code of conduct — worth adding the day the first stranger opens an issue, and not before.

---

## Decided

Recorded so they stop being discussed.

- **Name:** Fascicle. `fascicle.dev`, `github.com/davegomez/fascicle`, images on `ghcr.io/davegomez/fascicle`. The PyPI and npm names are taken by unrelated projects, which costs us nothing — we ship containers, not packages.
- **Licence:** GNU Affero General Public License v3.0, SPDX `AGPL-3.0-only`. This is the identifier GitHub shows and the one that goes in package metadata.
- **Full-text search:** Postgres `tsvector`. Adequate to a scale we will not reach, and one less service to run.
- **Backups:** `pg_dump` on a schedule, written somewhere that is not the same disk, with a restore performed at least once against a scratch database. Nothing at this scale justifies WAL archiving or point-in-time recovery, and an untested backup is not a backup — it is a file. Required regardless of how question 7 resolves — a local-only instance still holds the only copy of its own data.
- **Phase 1 scheduling:** a CLI invoked in a sleep loop. No scheduler dependency.
- **Async from the first commit:** `asyncpg` and `AsyncSession`, never the sync driver. Phase 1 runs one fetch at a time, but it runs on an event loop. A sync `Session` would turn Phase 3 into a rewrite of every query and every session boundary instead of an extraction, and a sync driver inside FastAPI's loop would stall every coroutine — a failure mode this decision removes outright rather than schedules for later. The cost is `await` on every call and `pytest-asyncio` in the test suite.

## Open questions

Not yet decided, with the phase by which each must be. A question still open past its phase gets decided in that week's review, by me, possibly badly — which is still better than defaulting.

| # | Question | Decide by |
|---|---|---|
| 1 | **`entry_states` model.** Row-per-state, high-water-mark, or something else? Needs real numbers, not preferences. | Phase 4 (schema is easier to change before `user_id` is threaded through) |
| 2 | **Folder tree representation.** Adjacency list with recursive CTEs, materialized path, or `ltree`? | Phase 2 |
| 3 | **Deduplication compromise.** `(feed_id, guid)` plus `content_hash` fallback fails in known ways. Which failures do we accept? | Phase 2, and written down |
| 4 | **Entry retention.** Forever, a rolling window, or per-feed? Affects partitioning, and is much cheaper to decide now. The base model is settled here; exposing it as a per-feed setting a user can change is the backlog item, not this. | Phase 3 |
| 5 | **DNS rebinding.** Pin the validated IP, or accept the risk and document it? | Phase 2 |
| 6 | **`fetch_log` retention.** It becomes the biggest table. Rolling window, aggregate-and-drop, or partition? | Phase 5 |
| 7 | **Deployment target.** A VPS this actually runs on, or local-only? Real usage generates real bugs, and real bugs are the curriculum. *What success looks like* assumes an always-on instance, so choosing local-only means editing that section too. | Phase 3 |

---

## What success looks like

Six months from now, three things are true:

The people who built it read their feeds through it, every day, on an instance they maintain.

That server has been running unattended for weeks, polling hundreds of feeds, and when something breaks the logs say what and why.

And anyone who worked on it can look at a system with a database, a job queue, a worker pool, and an HTTP API, and know how the pieces fit — because they built them, hit the failure modes, and fixed them.

The feed reader is the excuse. The system is the point.
