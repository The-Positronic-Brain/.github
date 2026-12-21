# Architecture

How The Positronic Brain and its reference implementation, **Robbie**, are built. This page is
a map: every claim here is backed by code, tests or an architecture decision record (ADR) in
the [`robbie`](https://github.com/The-Positronic-Brain/robbie) repository, and each section
says where to look. The project is pre-1.0 and has not been audited; where something is
designed but not built, this page says so.

## Overview

Robbie is a **second brain you host yourself**. One server, the **Brain Server**, owns all the
state: captured evidence, the claims drawn from it, the beliefs a person has accepted, the
missions being worked on, and the history of every change. Web, desktop and mobile clients
capture and review; agents read a compiled context and propose. None of them holds a copy of
the truth.

```mermaid
flowchart LR
  subgraph Clients
    WEB[Web workspace]
    DESK[Desktop app<br/>Tauri]
    AND[Android app]
    IOS[iOS app]
    AGENT[Agents and IDEs]
  end

  subgraph "Brain Server (owner-controlled)"
    API[brain-api<br/>HTTP + WebSocket]
    BW[brain-worker<br/>deterministic jobs]
    PG[(PostgreSQL<br/>RLS, journal, state,<br/>outbox queue)]
    OBJ[(Object storage<br/>audio and files)]
  end

  AIW[ai-worker<br/>Python compute]
  MCP[MCP server and<br/>brain CLI]

  WEB --> API
  DESK --> API
  AND --> API
  IOS --> API
  AGENT --> MCP --> API
  API --> PG
  API --> OBJ
  BW --> PG
  AIW -- "lease jobs, return proposals<br/>over HTTP" --> API
```

### Design principles

These are stated in the core README as design commitments and are covered by tests that fail
when they are violated.

1. **One authoritative writer.** PostgreSQL on the owner's machine is the system of record, not
   a cache or a projection ([ADR 0001](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0001-centralized-source-of-truth.md)).
   Clients keep an offline outbox and a small cache, not a replica.
2. **Every write is a command, every mutation emits an event.** The journal is the history; the
   current-state tables are updated in the same transaction
   ([ADR 0003](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0003-journal-plus-current-state.md)).
3. **Models propose; people accept.** Model output is untrusted data with provenance. It can
   become a *proposal*, never a belief
   ([ADR 0006](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0006-no-direct-llm-writes.md),
   [ADR 0023](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0023-acceptance-is-a-person.md)).
4. **Evidence is kept apart from inference.** Original evidence is immutable and versioned;
   claims, indexes and embeddings are derived and can be rebuilt.
5. **Every claim points at the exact span it came from.** A quotation that does not appear in
   the cited segment is rejected by the server.
6. **Retraction travels.** Withdrawing or correcting a claim flags everything that depended on
   it for review.
7. **Isolation is enforced by the database.** Tenancy is row-level security, not only
   application checks.
8. **Every object belongs to exactly one space, and every query names its scope.** There is no
   implicit "search everything".
9. **Everything is exportable**, without depending on any AI provider.

## Components

### PostgreSQL

The only stateful service that matters. It holds:

- **Tenancy and identity:** users, organizations, teams, spaces, memberships, devices, service
  principals and time-bounded grants.
- **The journal:** commands, events, idempotency keys, per-aggregate versions and an
  append-only audit trail.
- **Evidence and derived state:** evidence and its versions, documents and segments, claims,
  entities, missions, decisions, open loops, embeddings and context compilations.
- **The job queue:** an `outbox_jobs` table. Jobs are written in the same transaction as the
  state they describe, so the two cannot disagree; workers claim them with
  `FOR UPDATE SKIP LOCKED` under a time-bounded lease, with backoff and a dead-letter state
  ([ADR 0008](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0008-postgres-job-queue.md)).

Three database roles separate duties: a migrator that owns the schema, a non-owner runtime role
for the API with no `BYPASSRLS` and no DDL, and a worker role that can lease from the queue.
Schema changes are versioned SQL files with up and down scripts in `infra/migrations`.

### brain-api

A TypeScript service (HTTP and WebSocket) and the only component that applies commands. Its
code is organised into modules: identity, tenancy, journal, evidence, cognition, missions,
retrieval, context, models and attention.

- **Commands and events.** A single command executor runs the same sequence for every write:
  idempotency check, version load, authorization, command row, events, current-state update,
  outbox jobs, audit entry, commit. Publication to subscribers happens after commit.
- **Idempotency.** Clients send a command id; a retry replays the first result, and the same id
  with a different payload is refused with 409.
- **Change stream.** `GET /v1/changes` (cursor) and `WS /v1/realtime`.
- **OpenAPI.** The wire contract is generated from the schemas and checked in CI for drift
  (`docs/openapi.json`, described in `docs/api.md`).
- **Offline sync.** `POST /v1/client-commands/batch` accepts queued recordings and decisions in
  order; it is ordered, not atomic.

### brain-worker

A TypeScript worker that runs beside the server and connects to PostgreSQL directly, leasing
from `outbox_jobs`. It handles the deterministic work: parsing and segmenting captures,
indexing, applying transcripts and deciding whether a note should be sent on for extraction.

### ai-worker

A Python compute worker that sits **outside** the server's trust boundary. It has no database
access, no space ids and no way to enumerate storage. It authenticates as a service principal,
announces what it can do, leases jobs over HTTP (`/v1/workers/jobs/lease`) and returns results
as proposals.

- Handlers: embeddings, transcription (faster-whisper, with optional speaker diarization), and
  claim and entity extraction through an OpenAI-compatible endpoint chosen by configuration.
  Transcription and extraction are off unless configured.
- **Capabilities describe the machine.** A worker announces only handlers it can actually run, so
  audio is routed to a machine that can transcribe it. Jobs carry a sensitivity, and a worker's
  sensitivity ceiling decides whether it may receive them.
- It can run on a different machine from the server, for example a GPU host.

### MCP server and CLI

- **`mcp-server`** is a thin adapter over the same API for agents and IDEs, over
  stdio. It exposes a small set of tools, each requiring explicit `space_ids`. It deliberately
  has no generic execute tool and no way to accept or retract a claim
  ([ADR 0014](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0014-context-compiler-and-mcp-adapter.md)).
  Text an agent captures is recorded as the agent's, and the server can be configured to search
  only what the person wrote or said themselves.
- **`brain`** is the command-line client: opening a mission into a local `.brain/` projection,
  compiling context, searching, and importing a folder of Markdown notes.

### Contracts, SDK and shared packages

| Package | Role |
| --- | --- |
| `contracts` | TypeBox schemas: wire types, runtime validation, OpenAPI generation. Published as `@robbie-brain/contracts`. |
| `sdk-ts` | Typed client built on the contract, shared by interfaces. Published as `@robbie-brain/sdk`. |
| `domain` | Pure domain logic (truth maintenance, rank fusion, context budgeting, segmentation, secret scanning, claim grounding). It imports no framework, driver or model SDK. |
| `db` | Connection pool, tenant-scoped transactions, migration runner. |
| `mcp-server`, `cli` | Described above. |
| `connector-sdk` | Reserved for the contract third-party connectors will implement; not built yet. |

Android and iOS do not use the npm packages: they are native codebases that follow the same
published OpenAPI contract ([ADR 0017](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0017-mobile-and-watch-clients.md)).

### Connectors

**Planned, not built.** The design (filesystem, Git and a home-automation boundary) routes every
action through a propose, preview, approve, scoped-grant, execute, verify, receipt pipeline.
The desktop app already reads authorised local folders itself; see Clients below.

## Data model

Every cognitive row carries an organization id and exactly one space id.

| Concept | What it is |
| --- | --- |
| **Organization** | The tenant boundary. Roles: owner, admin, member, guest. Teams sit inside it. |
| **Space** | The unit of access and sharing. Kinds: personal, team, project, organization, home. Space roles: owner, editor, contributor, reader. An object lives in exactly one space; sharing creates a new object in the destination with a provenance reference ([ADR 0005](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0005-explicit-space-ownership.md)). |
| **Evidence** | What was captured: text, files, audio, images. Immutable, versioned, split into **segments** that can be cited. Each capture records where it came from (`user`, `device`, `connector`, `model`, `system`, `import`). Voice notes carry a timed transcript; a person's corrections are stored alongside what the model produced. |
| **Claim** | A statement with support: the segment and the quotation it rests on. Review states: `proposed`, `tentative`, `accepted`, `rejected`, `retracted`, `superseded`. Claims can depend on other claims and contradict each other. |
| **Belief** | A claim that a person has accepted and that has not been retracted or superseded. A belief can still be flagged "needs review" when something it depends on was retracted; it stays believed, and is also listed as in doubt. |
| **Entity** | A person, organization, project or place named by claims. Linked to a claim only when both the statement and the cited segment contain the name. A person can merge two names into one entity, reversibly ([ADR 0025](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0025-entities-named-by-claims.md)). |
| **Mission** | A unit of work with an objective and a definition of done, with decisions, plan nodes, open loops (questions waiting for an answer) and outcomes. |
| **Event and audit entry** | Each command emits events; the audit trail is append-only. |

Embeddings are stored per segment and are reconstructible. Search is hybrid: PostgreSQL
full-text and vector similarity fused by reciprocal rank fusion, with an optional cross-encoder
re-rank, and every hit carries a citation and its source type
([ADR 0013](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0013-hybrid-retrieval-and-embedding-provider.md),
[ADR 0024](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0024-provenance-reaches-retrieval.md)).

## Identity and devices

There are three kinds of actor in the journal: **user**, **service principal** and **system**.

- **People** authenticate through an OIDC relying-party *port*. Today it is backed by a local
  development issuer that signs real JWTs with a shared secret; the server refuses to start with
  it enabled in production. Wiring a production OIDC provider is **planned**.
- **Service principals** are non-human identities (kinds: worker, connector, integration). The
  ai-worker and agents act as service principals, and only through grants that name them. An
  agent never inherits its owner's permissions.
- **Devices** (phones, desktops) are registered principals with their own credentials, never a
  reused human session ([ADR 0019](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0019-device-credentials.md)):
  1. A signed-in person requests a **single-use pairing code** (web inbox or a dev command).
  2. The device generates a **P-256 key pair** in its hardware keystore and redeems the code,
     sending only the public key.
  3. For each session it asks for a **server-issued nonce**, signs it, and receives a
     short-lived device token.

  The device is looked up on every request, so revoking one lost phone takes effect within
  seconds and touches nothing else. A device session cannot enrol another device.

Notifications are decided once, on the server, against a per-person interruption budget (quiet
hours, hourly cap, minimum priority); the reason is recorded, and the inbox is always complete
([ADR 0020](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0020-attention-and-the-interruption-budget.md)).
Delivery to phones is polling, not push, so a self-hosted server does not depend on a third
party.

## Key flows

### From a voice note to a belief

```mermaid
sequenceDiagram
  actor P as Person
  participant C as Client
  participant A as brain-api
  participant D as PostgreSQL
  participant B as brain-worker
  participant W as ai-worker

  P->>C: Record (offline is fine)
  C->>A: Resumable upload and capture command
  A->>D: command, event, audit and outbox job (one transaction)
  W->>A: Lease transcription job
  W-->>A: Timed transcript (a proposal)
  A->>D: Store transcript, index segments
  B->>D: Lease job, enqueue extraction
  W->>A: Lease extract_claims job (redacted segment text)
  W-->>A: Candidate claims with segment id and quotation
  A->>A: Keep only quotations found verbatim in the cited segment
  A->>D: claim.propose as the worker's service principal
  P->>C: Review queue
  C->>A: claim.accept (a person or the person's device)
  A->>D: Claim becomes a belief
```

1. **Capture.** A client sends a command with a client-generated id. The server records the
   command, event, audit entry and the follow-up job atomically. Audio uploads are resumable,
   with a declared size.
2. **Transcription** (if enabled). The ai-worker returns a timed transcript, optionally with
   speaker labels. A person can correct it; the original model output is kept.
3. **Secret scanning.** Segments are scanned, and what is sent to a model is the redacted text
   ([ADR 0021](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0021-secret-scanning-at-the-segment.md)).
4. **Claim proposal** (if enabled). The worker asks a model for claims with a segment id and a
   quotation. The **server**, not the worker, decides what survives: the segment must belong to
   the job, the quotation must appear verbatim in it, and duplicates of live claims are skipped.
   Survivors are proposed as the worker's service principal
   ([ADR 0022](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0022-claim-extraction-as-proposals.md)).
   A grounded quotation proves a claim is *in the text*, not that it is true; the review queue
   is the control for that.
5. **Acceptance.** `claim.accept` requires a person. Any other actor gets 403 before the
   evidence rule is even consulted, however much evidence it cites.

### Retraction and correction

Retracting or correcting a claim marks it `retracted` or `superseded` (the row and its history
stay readable), then walks the dependency graph to a bounded depth and **flags** dependents for
review. It does not retract them: a retraction propagates doubt, not falsehood, and one
correction cannot empty a knowledge base. The response lists the flagged set with depths, and
the provenance endpoint shows the same blast radius before anyone acts
([ADR 0012](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0012-retraction-flags-dependents.md)).

### Building context for an agent

A **context compiler** turns a mission into a typed intermediate representation with named
sections, then projects it to JSON or Markdown. Sections are budgeted by priority against a
token limit; what is dropped is emptied and reported, so "no open contradictions" is
distinguishable from "you were not shown them". Each compilation records exactly what it
delivered. A mission has a revision, so a second agent can ask for only what changed since the
revision it already has, and two agents get the same manifest hash for the same state
([ADR 0014](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0014-context-compiler-and-mcp-adapter.md)).
Claims that are flagged or contested appear as uncertain, not verified.

### What an agent may and may not do

An agent can propose claims and decisions, attach support, flag a contradiction, and withdraw
or reword **its own** unaccepted proposals. It cannot accept a claim, retract or correct a
person's accepted claim, resolve a contradiction, or close or reopen a mission. Its answer to an
open loop is stored as a proposal that leaves the loop open, and a decision it records is stored
as proposed. These rules live in the command handlers
([ADR 0023](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0023-acceptance-is-a-person.md)).

## Clients

All clients talk to the Brain Server only through its published API contract.

- **Web workspace** ([`robbie-web`](https://github.com/The-Positronic-Brain/robbie-web)). Missions,
  the review queue, search, belief graph, entities, audit, and voice and text notes. Every
  statement carries a "standing rail" showing whether it is held, held but in doubt, proposed or
  contradicted, because a claim can be believed and in doubt at once
  ([ADR 0015](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0015-web-workspace-design.md)).
- **Desktop app** (same repository, Tauri). The same workspace plus a bridge to the local
  machine: only folders the person authorises, each with its own read, capture and Git grants.
  Scanning sends nothing; content leaves only when files are selected and captured. The token is
  held by the native process, never by the WebView
  ([ADR 0016](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0016-desktop-local-bridge.md)).
- **Android** ([`robbie-android`](https://github.com/The-Positronic-Brain/robbie-android)). Native
  Kotlin and Compose. Pairs with a hardware-keystore key, records offline, and queues recordings,
  transcript corrections and claim citations to drain in order when a connection returns.
  Notifications are polled.
- **iOS** ([`robbie-ios`](https://github.com/The-Positronic-Brain/robbie-ios)). Native Swift and
  SwiftUI, with the wire client and outbox in a separate package (`RobbieKit`). Its first pass
  covers recording and upload with an offline outbox.
- **Watch apps** (Apple Watch, Wear OS) are **planned**, as part of each platform's native app
  ([ADR 0017](https://github.com/The-Positronic-Brain/robbie/blob/main/adr/0017-mobile-and-watch-clients.md)).

Reading the state of each client honestly: the end-to-end path is exercised in automated tests,
and the Android app has been tried by hand on a real phone over a local network; the iOS app has
not been built and run on a device yet.

## Security model

The [threat model](https://github.com/The-Positronic-Brain/robbie/blob/main/docs/threat-model.md)
lists each threat, the controls and whether they are implemented, partial or only designed, and
also what is deliberately not defended against. The repository's
[`SECURITY.md`](https://github.com/The-Positronic-Brain/robbie/blob/main/SECURITY.md) explains
how to report a vulnerability privately. In summary:

- **Two layers, two jobs.** Row-level security isolates tenants and spaces: `ENABLE` and `FORCE`
  on every cognitive table, with request context set per transaction, so an unscoped query
  returns nothing rather than everything. **Who may do what inside a space** (for example, that
  only a person accepts a claim) is enforced in the command handlers, not by RLS.
- **Non-interference is tested** with a suite that runs as the same non-owner role the API uses,
  including that knowing another tenant's id gets nothing and that a forbidden read is
  indistinguishable from a missing one.
- **Compute workers are untrusted by construction:** no database credentials, only the leased
  job's payload, and no ability to author evidence.
- **Memory poisoning** is handled at the write path (proposals only, verbatim quotations,
  person-only acceptance) and at retrieval (provenance on every hit, optional source filters).
  A person who accepts a poisoned claim has still made it believed; provenance and retraction
  make that findable and reversible.
- **Not built yet** (see the threat model for the current list): backups and encrypted backup
  targets, complete deletion with key destruction, rate limits, sandboxed connectors.
- A compromised Brain Server host and a malicious installation owner are explicitly out of
  scope: the owner is the root of authority.

## Measurements

Retrieval, extraction, retraction and poisoning experiments live under `evals/` in the core
repository, with their methods and caveats in `evals/README.md` and the ADRs. This page quotes
no figures; read the primary sources.

## Repository map and where next

| Repository | Contents |
| --- | --- |
| [`robbie`](https://github.com/The-Positronic-Brain/robbie) | `services/brain-api`, `services/brain-worker`, `services/ai-worker`; `packages/` (contracts, domain, db, sdk-ts, mcp-server, cli, connector-sdk); `infra/` (migrations, compose, backup notes); `adr/`; `docs/`; `evals/` |
| [`robbie-web`](https://github.com/The-Positronic-Brain/robbie-web) | Web workspace, Tauri desktop app, shared UI |
| [`robbie-android`](https://github.com/The-Positronic-Brain/robbie-android) | Android app |
| [`robbie-ios`](https://github.com/The-Positronic-Brain/robbie-ios) | iOS app and `RobbieKit` |

Good next reads:

- [Architecture decision records](https://github.com/The-Positronic-Brain/robbie/tree/main/adr),
  including why the alternatives lost.
- [Threat model](https://github.com/The-Positronic-Brain/robbie/blob/main/docs/threat-model.md).
- [API notes](https://github.com/The-Positronic-Brain/robbie/blob/main/docs/api.md) and the
  generated OpenAPI document.
- [Quick start](https://github.com/The-Positronic-Brain/robbie#quick-start) in the core README.
