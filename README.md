<div align="center">

<img src="assets/banner/header.svg" width="100%" alt="Leon, React Node.js TypeScript" />

<img src="assets/banner/typing.svg" alt="React + Next.js + TypeScript, Node.js + NestJS + PostgreSQL, Row Level Security in the database, e-invoices that pass the KoSIT validator, hybrid RAG search over pgvector, Raft and a write-ahead log of my own in Go" />

<br />

<a href="https://zeit-demo.dmn-software.com"><img src="assets/badges/dmn-zeit.svg" alt="DMN Zeit demo, live" /></a>
<a href="https://ledger.dmn-software.com"><img src="assets/badges/ledger-demo.svg" alt="dmn-ledger demo, live" /></a>
<a href="https://github.com/Demonisreal/dmn-mako"><img src="assets/badges/dmn-mako-wip.svg" alt="dmn-mako, work in progress" /></a>
<a href="https://github.com/Demonisreal/kriegich"><img src="assets/badges/kriegich.svg" alt="Kriegich, Android app" /></a>
<a href="https://notebook.dmn-software.com"><img src="assets/badges/notebooklm-clone.svg" alt="NotebookLM clone, live" /></a>
<a href="https://minigames.dmn-software.com"><img src="assets/badges/minigames.svg" alt="Minigames, live" /></a>
<a href="https://status.dmn-software.com"><img src="assets/badges/status-page.svg" alt="Status page, live" /></a>

</div>

---

## Who I am

**React, Node.js and TypeScript** across the whole stack: schema, API, interface, deployment.
One language from the database driver up to the button, which means the types that describe a row
are the same types the component renders. I like the systems where the hard part sits in the data
layer, such as retrieval, access control and migrations that survive contact with production. Lately
that means business software with roles, approvals and a month-end close, where a wrong number is
a legal problem and not just a bug. For a service that should be one binary on a machine nobody
logs into, I write Go. And right now I am building a larger system in Java and Spring Boot.

- ⏱️ **[dmn-zeit](https://github.com/Demonisreal/dmn-zeit)**, NestJS, React and Postgres: working time, leave and invoices under German labour and tax law, with roles, approvals and a month-end close. [Try the demo](https://zeit-demo.dmn-software.com)
- 📒 **[dmn-ledger](https://github.com/Demonisreal/dmn-ledger)**, a replicated double-entry ledger in Go with its own Raft and write-ahead log. Its simulator and tests have to find 22 planted bugs. [Break it](https://ledger.dmn-software.com)
- ⚡ **[dmn-mako](https://github.com/Demonisreal/dmn-mako)**, work in progress: market communication for a small German electricity supplier in Java 25 and Spring Boot 4, with its own streaming EDIFACT library, rule checks per format version and supplier switching end to end. Meter readings and the cockpit are still to come
- ⏰ **[kriegich](https://github.com/Demonisreal/kriegich)**, an everyday Android app in Flutter, Rust and Kotlin. Its alarm only stops once you have photographed the right thing in your flat, and it needs neither an account nor a network
- 🔍 **[notebooklm-clone](https://github.com/Demonisreal/notebooklm-clone)**, Next.js and NestJS over Postgres with hybrid vector and full text retrieval. [Try it](https://notebook.dmn-software.com)
- 🎮 **[dmn_minigame](https://github.com/DMN-Software/dmn_minigame)**, React and Node, with a leaderboard that cannot be lied to: the server replays your inputs and computes the score itself
- 📡 **[dmn-status](https://github.com/Demonisreal/dmn-status)**, a Go uptime service watching HTTP, TCP and game server (FXServer) targets, with a public page in German and English. [See it](https://status.dmn-software.com)
- 🍲 Contributed to **[mealie](https://github.com/mealie-recipes/mealie)**, a self-hosted recipe manager: [fixed cut-off units and quantities](https://github.com/mealie-recipes/mealie/pull/9404) in the ingredient editor
- 💼 Working as **DMN Software** (sole proprietorship) for a handful of regular clients, in React, Vue, Lua and Go
- 🏗️ Before that, as a full-stack developer: a **platform for care professionals**, in daily use and shipped as a native iOS and Android app
- 🧭 And before that: **technical coordination** for an LMS and an identity verification app used by around 130 German public health offices, both Laravel and React

---

## Tech I reach for

<table>
<tr>
<td valign="top" width="50%">

**Main stack**

![TypeScript](assets/badges/typescript.svg)
![React](assets/badges/react.svg)
![Next.js](assets/badges/next-js.svg)
![Node.js](assets/badges/node-js.svg)
![NestJS](assets/badges/nestjs.svg)
![Fastify](assets/badges/fastify.svg)
![Tailwind CSS](assets/badges/tailwind.svg)

**Also shipped with**

![Go](assets/badges/go.svg)
![Rust](assets/badges/rust.svg)
![Flutter](assets/badges/flutter.svg)
![Kotlin](assets/badges/kotlin.svg)
![SvelteKit](assets/badges/sveltekit.svg)
![Vue](assets/badges/vue.svg)
![Laravel](assets/badges/laravel.svg)
![PHP](assets/badges/php.svg)
![Lua](assets/badges/lua.svg)

**Building with right now**

![Java](assets/badges/java.svg)
![Spring Boot](assets/badges/spring-boot.svg)
![Kafka](assets/badges/kafka.svg)

</td>
<td valign="top" width="50%">

**Data**

![PostgreSQL](assets/badges/postgresql.svg)
![pgvector](assets/badges/pgvector.svg)
![SQLite](assets/badges/sqlite.svg)
![Supabase](assets/badges/supabase.svg)
![SQL](assets/badges/sql.svg)

**Platform**

![Docker](assets/badges/docker.svg)
![GitHub Actions](assets/badges/actions.svg)
![Capacitor](assets/badges/capacitor.svg)
![Caddy](assets/badges/caddy.svg)
![Git](assets/badges/git.svg)

</td>
</tr>
</table>

---

## Selected work

### ⏱️ [dmn-zeit](https://github.com/Demonisreal/dmn-zeit) &nbsp;·&nbsp; [live demo](https://zeit-demo.dmn-software.com)

> Working time, leave and invoices under German law, where every figure shows what it is made of.

Time tracking for small businesses with flextime, plus a workspace for freelancers who bill by the
hour. The demo builds a sandbox per visitor, a made-up tax office with twelve people and a
freelancer next to it, and lets you switch between employee, team lead, HR, admin and freelancer
without a password. A large part of the rules lives in Postgres itself, so the API cannot talk its
way around them.

|  |  |
|---|---|
| **Labour law** | Checks under §§ 3, 4, 5 and 9 ArbZG as notices with section and rule version, leave under the BUrlG with carry-over and expiry, flextime caps, public holidays of all 16 federal states |
| **Invoices** | § 14 UStG with gap-free numbers from a locked counter row, reverse charge, small business, cancellation invoices, XRechnung and ZUGFeRD as PDF/A-3 |
| **Integrity** | Append-only journals, a trigger locks closed months, `EXCLUDE USING gist` stops overlapping bookings, the clock time is the database's `now()` |
| **Security** | RLS with `FORCE` per tenant, argon2id with pepper, passkeys and TOTP, step-up before issuing, a test that compares every route with a role matrix |
| **Tests** | 1709 unit, 1006 integration against Postgres in Testcontainers, 20 Playwright runs on desktop and mobile, KoSIT and veraPDF on the generated invoices |
| **Stack** | NestJS 11, Kysely, PostgreSQL 17, React 19, TanStack Router and Query, React Aria, Vite, German and English |

![TypeScript](assets/badges/typescript.svg)
![NestJS](assets/badges/nestjs.svg)
![React](assets/badges/react.svg)
![PostgreSQL](assets/badges/postgresql.svg)
![Docker](assets/badges/docker.svg)
![All rights reserved](assets/badges/license-all-rights-reserved.svg)

### 📒 [dmn-ledger](https://github.com/Demonisreal/dmn-ledger) &nbsp;·&nbsp; [live demo](https://ledger.dmn-software.com)

> Double-entry bookkeeping on three or five nodes that loses no acknowledged transfer and books none twice, as long as a majority is up.

A replicated ledger in Go with its own Raft and its own write-ahead log, no consensus library
underneath. That promise has to hold when nodes crash in the middle of a write, when messages are
lost or reordered, when the network splits, when clocks are wrong and when a disk returns broken
data. It is checked, not proven: a deterministic simulator runs the real node code against those
faults and judges every run. In the demo you can kill a node, freeze it, cut it off or flip a bit
in its log, and then watch the whole ledger being counted again.

|  |  |
|---|---|
| **Ledger** | Accounts and transfers, pending transfers that are posted, voided or expire, linked chains that succeed or fail as a whole, exactly-once through client sessions |
| **Consensus** | Raft core without I/O: pre-vote, check-quorum, ReadIndex for linearizable reads, snapshots for followers that fell behind |
| **Storage** | Segmented WAL with checksums and torn-write handling. A node that finds a flipped bit in data it had acknowledged stops voting until the leader has repaired it |
| **Testing** | Deterministic simulator with network, disk and clock faults, checkers for safety and linearizability, 22 planted bugs the tests have to find, a chaos test with three real processes under `kill -9` and `SIGSTOP` |
| **Audit trail** | Hash chain over batches, a Merkle tree per batch, receipts stamped with Ed25519 that anyone can check offline, in Go or with WebCrypto in the browser |
| **Interfaces** | `ledgerd` with its own binary protocol over TCP, a Go SDK that retries across nodes and tells "not sent" from "outcome unknown", `ledgerctl` on the command line |
| **Measured** | Open load against Postgres on the same laptop, raw data in the repo. At a load both hold, Postgres answers faster. One node held 256,000 transfers a second, batched Postgres 32,000 |
| **Not yet** | TLS, authentication, membership changes. The README says what each gap means today |

![Go](assets/badges/go.svg)
![Raft](assets/badges/raft.svg)
![Docker](assets/badges/docker.svg)
![Caddy](assets/badges/caddy.svg)
![All rights reserved](assets/badges/license-all-rights-reserved.svg)

### ⚡ [dmn-mako](https://github.com/Demonisreal/dmn-mako) &nbsp;·&nbsp; work in progress

> The market communication of a small German electricity supplier: read, check and answer EDIFACT files, switch customers in and out, keep every deadline.

Every electricity supplier in Germany exchanges EDIFACT messages with grid and metering operators,
under rules that change with each format version and deadlines counted in market working days.
dmn-mako does that for a small supplier as a modular monolith. It is not finished. The platform,
the incoming side and supplier switching in both directions work end to end, meter readings, the
Angular cockpit and the operations side are not built yet. The README keeps a table of what exists
and what does not.

|  |  |
|---|---|
| **EDIFACT** | Own streaming reader and writer for UTILMD, MSCONS, APERAK and CONTRL, no framework underneath, with a memory test under a 32 MiB heap |
| **Validation** | Syntax and AHB checks per format version for 25 check identifiers, rules kept as YAML data, answered with CONTRL and APERAK within their deadlines |
| **Processes** | Supplier switching as new and as previous supplier, a market working day calendar for 2025 to 2027, anything unclear parked as a clarification case, a simulator playing grid and metering operator |
| **Interfaces** | REST API for sales with an Idempotency-Key and Problem Details, described in OpenAPI, process events on Kafka through an outbox |
| **Architecture** | Spring Modulith with a database schema per module, boundaries checked by Spring Modulith and ArchUnit, 14 ADRs and an arc42 document |
| **Tests** | 2,312 tests: unit, property based, architecture, integration with Testcontainers and end to end against the simulator. PIT kills 88 to 97 % of the mutants, CI fails below 80 % |
| **Stack** | Java 25, Spring Boot 4, Spring Modulith, PostgreSQL, Kafka, Keycloak, Docker Compose |
| **Not yet** | Meter readings and substitute values, the Angular cockpit, Helm, dashboards, a demo |

![Status: Work in progress](assets/badges/status-work-in-progress.svg)
![Java](assets/badges/java.svg)
![Spring Boot](assets/badges/spring-boot.svg)
![PostgreSQL](assets/badges/postgresql.svg)
![Kafka](assets/badges/kafka.svg)
![Docker](assets/badges/docker.svg)
![All rights reserved](assets/badges/license-all-rights-reserved.svg)

### ⏰ [kriegich](https://github.com/Demonisreal/kriegich) &nbsp;·&nbsp; Android, in German

> An alarm that rings until you have photographed the coffee machine, and the rest of the day around it.

An Android app for getting up, cooking, shopping, the household and getting out. It runs without an
account and without a network, a server of your own is optional. Flutter draws and stores, Rust
decides, Kotlin does what has to keep running while the app is closed. How the parts fit together is
in [docs/AUFBAU.md](https://github.com/Demonisreal/kriegich/blob/main/docs/AUFBAU.md), written in
German like the app itself.

|  |  |
|---|---|
| **Alarm** | A small neural network on the phone compares the camera picture with your own photos. The plan is readable before the first unlock, so a restart overnight does not silence it. A randomised test with restarts and clock changes checks that no promised alarm is lost |
| **Rules** | Every decision is a pure Rust function with no clock, database or network, checked against about 3,000 JSON cases |
| **Kitchen** | Dishes from what is in the fridge, a shopping list by aisle, receipts and leaflets read from a photo, a cooking plan that gets everything done at the same time |
| **Mountains** | Your steps climb one of 44 real mountains, drawn from elevation data packed to about 30 KB each |
| **Privacy** | Encrypted SQLite with the key in the Android Keystore. Sync is sealed on the phone, so the server stores entries it cannot read. Only the AI features send photos and lists in the clear, through your own server and with your own key |
| **Tests** | About 7,500 in Flutter, 400 in Kotlin, plus the Rust side and the server against Postgres |
| **Stack** | Flutter, Rust, Kotlin, SQLite, axum, PostgreSQL, Docker Compose |

![Flutter](assets/badges/flutter.svg)
![Rust](assets/badges/rust.svg)
![Kotlin](assets/badges/kotlin.svg)
![SQLite](assets/badges/sqlite.svg)
![PostgreSQL](assets/badges/postgresql.svg)
![All rights reserved](assets/badges/license-all-rights-reserved.svg)

### 📓 [notebooklm-clone](https://github.com/Demonisreal/notebooklm-clone) &nbsp;·&nbsp; [live demo](https://notebook.dmn-software.com)

> Upload your sources, chat with them, and trace every sentence of the answer back to the passage it came from.

A self-hosted NotebookLM. The interesting part is not the chat window. It is the retrieval path,
and the fact that authorisation is enforced by the database rather than by the API layer.

|  |  |
|---|---|
| **Retrieval** | Hybrid search, vector similarity *and* full text, merged with Reciprocal Rank Fusion ([write-up](https://github.com/Demonisreal/notebooklm-clone/blob/main/docs/hybrid-search.md)) |
| **Citations** | Numbered, clickable, scroll straight to the highlighted passage in the source |
| **Security** | Row Level Security in Postgres. The browser never queries tables directly; auth, storage and realtime go through Supabase under the same policies |
| **Ingestion** | PDF, DOCX, TXT, Markdown, URLs, pasted text, processed in the background with status streamed over Supabase Realtime |
| **Studio** | Generated briefings, FAQs, study guides, mind maps and AI voiced audio overviews |
| **Stack** | Next.js 16, NestJS 11, PostgreSQL 17 with pgvector 0.8, Supabase, Gemini, Tailwind 4 |

![TypeScript](assets/badges/typescript.svg)
![Next.js](assets/badges/next-js.svg)
![NestJS](assets/badges/nestjs.svg)
![Supabase](assets/badges/supabase.svg)
![All rights reserved](assets/badges/license-all-rights-reserved.svg)

### 🎮 [dmn_minigame](https://github.com/DMN-Software/dmn_minigame) &nbsp;·&nbsp; [play it](https://minigames.dmn-software.com)

> Twelve minigames with a leaderboard that cannot be lied to.

A browser leaderboard is normally an invitation: `POST /score {"score": 999999}`. The usual
defences still validate a number the client made up. Here that number does not exist. The client
submits **the inputs it pressed**, and the server replays the run to compute the score itself.

|  |  |
|---|---|
| **Anti-cheat** | Server issued seed, client returns a delta compressed input log, `replay()` produces the score. No score ever crosses the wire |
| **Determinism** | Hand rolled mulberry32 PRNG instead of `Math.random`, fixed 60 Hz ticks, no wall clock, no transcendental maths. Client and server must agree bit for bit |
| **One contract** | Every game is a `Sim` with `step(input)`, `score`, `over`. The UI only draws, the API never draws |
| **Privacy** | IPs are only ever stored and rate limited as `sha256(ip + salt)`, and `trustProxy` is deliberately scoped so `X-Forwarded-For` cannot be spoofed |
| **Lean by choice** | Two prod dependencies in the API, two in the frontend, `node:sqlite` from the standard library, no ORM, no build step on the server |

![TypeScript](assets/badges/typescript.svg)
![React](assets/badges/react.svg)
![Fastify](assets/badges/fastify.svg)
![Docker](assets/badges/docker.svg)
![All rights reserved](assets/badges/license-all-rights-reserved.svg)

### 📡 [dmn-status](https://github.com/Demonisreal/dmn-status) &nbsp;·&nbsp; [status page](https://status.dmn-software.com)

> An uptime service that waits before it calls something down, and says how long it was gone.

Self-hosted monitoring in Go. One binary, the standard library plus a CGO free SQLite driver and
`x/crypto`, no JavaScript build step anywhere. The work sits in the check path and the state
around it rather than in the page: a check resolves the hostname first and only then decides
whether it may dial the address it got back, so a record that flips to a private IP between
resolution and connect is refused. MIT licensed, so you can use it as you like.

|  |  |
|---|---|
| **Checks** | HTTP with an expected status range and an optional keyword, plain TCP, and FXServer `info.json` / `players.json` for version and player count. Counts only, never names |
| **Scheduling** | One goroutine per target with a random offset and jitter, at most eight checks in flight, shutdown through `context` |
| **Incidents** | Opened after several consecutive failures rather than the first one, closed by the next success. Mail on both, the recovery carries the duration |
| **History** | Raw results for 30 days, rolled up per hour after that. Availability over 24 h, 7 d and 30 d, a 90 hour bar and the latency curve, drawn server side as inline SVG |
| **Hardening** | argon2id, `__Host-` cookies, CSRF over an origin check plus a masked token, login limited per IP, a CSP without inline code, `/metrics` behind a bearer token |
| **Deployment** | distroless image with a read-only filesystem behind Caddy, `go test -race` and govulncheck in CI |

![Go](assets/badges/go.svg)
![SQLite](assets/badges/sqlite.svg)
![Docker](assets/badges/docker.svg)
![Caddy](assets/badges/caddy.svg)
![MIT](assets/badges/license-mit.svg)

---

## Where I have shipped

|  | Role | What it was | Stack |
|---|---|---|---|
| **Now** | Owner, DMN Software | Sole proprietorship, work for a handful of regular clients | Lua, React, Vue, Go |
| **Before** | Full-Stack Developer | Platform for care professionals, in daily use and shipped as a native iOS and Android app | SvelteKit, Supabase, Capacitor |
| **Before** | Technical coordination | Learning management system | Laravel, React |
| **Before** | Technical coordination | Identity verification app running at around 130 public health offices across Germany | Laravel, React |

---

## How I work

- **The schema comes first.** Constraints, foreign keys and Row Level Security in the database, so a bug in the API layer cannot turn into a data leak.
- **Rules without a clock.** In dmn-zeit the labour law sits in a package with no I/O where "now" is a parameter, so a night shift across the daylight saving change is an ordinary unit test.
- **Tests where it can go wrong quietly.** Invoice numbers under concurrency, RLS on every tenant table, e-invoices against the official validator. The happy path gets fewer.
- **Break it on purpose.** dmn-ledger has 22 bugs behind a build tag, and the simulator and the tests have to find every one of them. A test suite that never fails has not shown that it can.
- **Kill the mutants, not just the lines.** dmn-mako runs PIT in CI and fails the build when fewer than 80 % of the mutants die. Coverage only says a line ran, not that a test would notice it changing.
- **Measure against the boring option.** The ledger is benchmarked against a plain Postgres on the same disk, and the README says where Postgres wins.
- **Write down the parts that are hard to re-derive.** Why the retrieval is hybrid, why RRF and not a weighted score, [that kind of thing](https://github.com/Demonisreal/notebooklm-clone/blob/main/docs/hybrid-search.md).
- **One codebase, both platforms.** Capacitor over a separate Swift and Kotlin app, as long as the product does not need the difference.
- **Pin what I did not write.** In dmn-zeit and dmn-status, actions by commit SHA and base images by digest. A build that was green last month should still mean the same thing.

---

## Using the code

The repositories here are public so you can read them, not so you can reuse them. All rights are
reserved: no use, copying, modification or redistribution, in whole or in part, without my written
permission. That covers dmn-zeit, notebooklm-clone, dmn-ledger, dmn-mako, kriegich and
dmn_minigame.

dmn-status is the exception: it is under the MIT licence, so you are free to use, change and
redistribute it.

---

<div align="center">

### Open to interesting work

React, Node.js and TypeScript, ideally somewhere the database is treated as part of the design.

<a href="mailto:kontakt@dmn-software.com"><img src="assets/badges/kontakt-at-dmn-software-com.svg" alt="Mail kontakt@dmn-software.com" /></a>

<img src="assets/banner/footer.svg" width="100%" alt="" />

</div>
