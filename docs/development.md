# Development

Running Quoroom on your machine, the repository's scripts, and what the tests check. For hosting, see [`hosting.md`](hosting.md); for the code's layout, see [`architecture.md`](architecture.md).

## Getting started

You need a current Node release and pnpm. `corepack enable` installs the version the repository pins.

```sh
pnpm install
pnpm grant-admin --env workerd --email admin@example.org --name "Admin Example"   # prints a one-time link
pnpm workerd --mode pilot   # serves on http://127.0.0.1:8787; open the link
```

`pnpm openorange dev` runs the same on OpenOrange (use `--env openorange` for the link).

## Scripts

| Script | What it does |
| --- | --- |
| `pnpm workerd [--mode demo\|pilot] [port]` | Builds and serves everything on `workerd`, with a local database |
| `pnpm openorange dev\|deploy\|database\|config` | Runs or deploys on OpenOrange |
| `pnpm cloudflare:plan\|deploy\|destroy <stage>` | Runs on Cloudflare, one Worker and database per stage |
| `pnpm test-env:up\|down test_<name>` | A throwaway test environment on Cloudflare |
| `pnpm alerts:plan\|deploy` | E-mail alerts for new errors in the account's Workers |
| `pnpm grant-admin` | The first account of an environment; `--reset` issues a reset link |
| `pnpm smoke <address>` | Read-only check of a deployment |
| `pnpm rehearsal <address>` | The full rehearsal through the web UI ([`operating.md`](operating.md)) |
| `pnpm --filter @quoroom/e2e e2e` | Browser tests on `workerd` |
| `pnpm check` | Typecheck, lint, migration check, tests and build, as CI runs them |
| `pnpm migrations:check` | Rejects migrations that would break an older version |
| `pnpm compat:check` | Runs each frozen version's storage tests on the latest schema |
| `pnpm demo:plan\|deploy`, `snapshots:prepare`, `users:add` | The demo stack, its snapshots and demo accounts |

## Testing

- **Property tests** (fast-check) for the pure rules: templates, permissions, approvals, drafts, redaction and numbering.
- **Repository contract tests**: one suite run against in-memory storage, SQLite with every migration, a fake D1 and `workerd`.
- **API tests** with several accounts, above all checking what each one must not see.
- **Story and scene tests** (Foldkit) for every screen, without a browser.
- **Browser tests** (`packages/e2e`) on `workerd`: the main path in Chromium, and a sweep of every route at phone and desktop width in its loaded, empty, loading and error states. The rehearsal runs in Chromium, against a local host or a test environment.
- **Compatibility**: `migrations:check` rejects breaking migrations, and `compat:check` runs every frozen version's storage tests ([`architecture.md`](architecture.md#how-versions-share-one-database)).

All test data is synthetic.
