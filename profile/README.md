<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/The-Positronic-Brain/.github/main/profile/logo-dark.svg">
    <img alt="The Positronic Brain" src="https://raw.githubusercontent.com/The-Positronic-Brain/.github/main/profile/logo-light.svg" width="480">
  </picture>
</p>

<p align="center">
  <strong>Continuity for human–AI work.</strong><br>
  <em>Your work should survive every model.</em>
</p>

---

**The Positronic Brain is an open cognitive infrastructure for verifiable continuity across people, agents, tools and models.** It keeps missions, evidence, beliefs, decisions, actions and outcomes as portable, verifiable state, so that changing the model, the tool or the device does not mean starting over.

**Robbie is its self-hostable reference implementation:** a second brain you run yourself, with an owner-controlled **Brain Server** and clients for the web, desktop and mobile.

## What makes it different

- **Models never hold authority.** A model may _propose_ a claim; only a person accepting it makes it a belief. Every claim points to the exact span of evidence it came from, and a quotation that is not in the source is rejected by the server.
- **Retraction travels.** When evidence is withdrawn, what depended on it is withdrawn too, and the context handed to an agent stops including it.
- **Isolation is enforced by the database,** with row-level security per tenant, not by application code alone.
- **You host it.** Postgres, a TypeScript API and a Python compute worker, on your own machine or server.

## Repositories

| Repository                                                         | What it is                                                              |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| [`robbie`](https://github.com/The-Positronic-Brain/robbie)         | The Brain Server, contracts, SDK, workers, MCP server, CLI, ADRs, evals |
| [`robbie-web`](https://github.com/The-Positronic-Brain/robbie-web) | Web workspace and Tauri desktop app                                     |
| [`robbie-android`](https://github.com/The-Positronic-Brain/robbie-android) | Native Android app                                              |
| [`robbie-ios`](https://github.com/The-Positronic-Brain/robbie-ios) | Native iOS app and its client library                                   |

Packages on npm: [`@robbie-brain/contracts`](https://www.npmjs.com/org/robbie-brain) and `@robbie-brain/sdk`.

## Architecture

How the system is built, from the database to the clients, is described in [`ARCHITECTURE.md`](https://github.com/The-Positronic-Brain/.github/blob/main/profile/ARCHITECTURE.md).

How every client looks and reads the same is described in [`DESIGN.md`](https://github.com/The-Positronic-Brain/.github/blob/main/profile/DESIGN.md).

## Status

Early and moving. The core path is built and tested end to end, and measured against public memory benchmarks; a paper describing the architecture and the measurements is in preparation. Expect interfaces to change before 1.0. Not every repository above is public yet.

## Licence and security

Everything is released under **AGPL-3.0**. Please report vulnerabilities privately, as described in the `SECURITY.md` of the `robbie` repository, rather than in a public issue.
