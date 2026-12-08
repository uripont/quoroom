# Architecture

Quoroom is for people who write reports together and have them approved by a committee. Its first users are the case managers and committee members of MSF's ethics and behaviour functions. It is an **internal** tool: it starts from a case that has already arrived and never takes reports from reporters. Nothing in the code is specific to one organisation. Templates, roles, units and the look are data, set in the app ([`templates.md`](templates.md)).

## The big picture

```mermaid
flowchart LR
  browser["Browser<br/>web app (apps/web, Foldkit)"]
  subgraph worker["Worker, one per deployment (apps/api)"]
    assets["Static assets<br/>the web app's build"]
    api["RPC API under /api<br/>authorisation and redaction"]
    pass["Notification pass"]
  end
  cron["Cron Trigger<br/>or POST /api/tick on workerd"]
  db[("Database<br/>D1, or SQLite elsewhere")]
  inbox["In-app inbox"]
  domain["packages/domain<br/>pure rules and the API contract"]
  pdf["packages/pdf<br/>PDF renderer"]

  browser -->|"page"| assets
  browser -->|"/api"| api
  api --> db
  cron --> pass
  pass --> db
  pass -->|"writes"| inbox
  domain -.->|"shared by"| browser
  domain -.->|"shared by"| api
  pdf -.->|"used in"| browser
```

- **One Worker per deployment** serves the web app and the API. The web app is static files; the API lives under `/api`.
- **Pure rules.** `packages/domain` has no clock, no randomness, no I/O and no UI. The same rule gives the same answer in the browser, in the Worker and in the tests.
- **One database,** behind a narrow SQL seam. D1 on Cloudflare; SQLite-compatible storage elsewhere.
- **The notification pass** runs on a schedule. It sends review requests and reminders to the in-app inbox, and settles rounds whose deadline has passed. A pass that stops halfway is safe to run again.

### Repository layout

| Path | What it is |
| --- | --- |
| `apps/web` | The web app (Foldkit), built into the Worker's static assets |
| `apps/api` | The Worker: the API, authorisation, redaction, the notification pass, migrations |
| `packages/domain` | Pure rules shared by the web app and the Worker, and the API contract |
| `packages/pdf` | The PDF renderer, used in the browser from stored versions; PDFs are never stored |
| `packages/e2e` | Browser tests and the rehearsal |
| `infra` | How Quoroom is deployed: one definition, several hosts |
| `docs` | The guides, including this one |

## The API

The API is one Effect RPC contract, defined in `packages/domain/src/api`. The web app and the Worker both import it, so a change to a procedure fails the typecheck on both sides. `rpcs.ts` declares the procedures in two groups: a public group for signing in and following links, and a signed-in group for everything else. `procedures.ts` records who may call each procedure. The server enforces that on every request; the table is there to keep the documentation honest.

The contract follows a few design rules:

- **Refusals do not reveal what exists.** A report, draft or template the caller may not see answers exactly like one that does not exist.
- **Every procedure declares its errors.** A read never returns a write's error.
- **The server chooses the view.** Reviewers never pick between the redacted and the full text. The server picks it from their role, and reviewer responses carry nothing that only an author may see.
- **Payloads stay small.** No procedure takes or returns a whole document. Sections are read and saved one at a time.
- **Work the browser can do alone stays there.** Name suggestions and PDFs are computed in the browser, from content only the author has, and are never sent to the server.

Image bytes do not go through RPC. They use a plain route, `/api/images`, which takes an image in chunks and serves it back only to readers whose version refers to it. A missing, unreferenced or unknown image gets the same not-found answer. A redacted reader sees an image only while the author still marks it safe, so withdrawing the mark takes effect at once.

## How versions share one database

Older versions of Quoroom can run beside the latest one, against the same database, so every change must keep them working. The same rule is what makes rolling back the code safe.

- **Expand only.** A migration may add a table, a nullable column or an index. It never renames, drops or retypes a column. `pnpm migrations:check` enforces this.
- **New fields are nullable, or have a default.** An older reader that finds one missing reads it as unknown, not as an error.
- **Write only the columns you own.** An update names its columns, so an older version cannot erase a field it does not know.
- **Store facts, compute the rest.** Derived values, such as a status grid, are computed when read, never stored.
- **Frozen versions are tested.** `pnpm compat:check` runs each frozen version's storage tests against the latest schema.

## Stack

- **Cloudflare:** Workers, static assets, D1 and Cron Triggers.
- **Alchemy:** deployments as typed infrastructure, in `infra/`.
- **Foldkit:** the web app, in the Elm architecture on Effect.
- **Effect:** schemas, services and RPC, shared by the domain and the Worker.
- **Tiptap** for rich text, and **pdfmake** for PDFs.
- **Tests and tooling:** Vitest, fast-check, Playwright, TypeScript, Vite, pnpm workspaces, oxlint and oxfmt.

For where Quoroom runs, see [`hosting.md`](hosting.md). For running it day to day, see [`operating.md`](operating.md). For working on it, see [`development.md`](development.md).
