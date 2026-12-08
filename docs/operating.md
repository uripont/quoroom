# Operating Quoroom

How to run a deployment once it is live ([`hosting.md`](hosting.md) covers getting it there). The commands use `<stage>` for the environment's name; on another host, use its `--env` and its deploy or start command.

## The data rule

A deployment in use holds real reports. Nobody reads or copies its data, not the operator and not a developer.

- Do not query the database, export it, copy it or screenshot its screens.
- Reproduce problems with invented data, on a test environment or a local host. Keep fixtures, tests, logs and screenshots synthetic.
- Give as few people as possible access to the hosting account. The operator can technically read the database.
- The only copy of the content outside the database is what authors download themselves ([Export](#5-export)).

## 1. The first account

The operator grants the first account, which can manage People, Theme and [Templates](templates.md). It gets a one-time link:

```sh
pnpm grant-admin --env <stage> --email <email> --name "<name>" --origin https://<address>
pnpm cloudflare:deploy <stage>   # imports the generated SQL
```

- Give the link to that person directly. It expires after a few days and works once; they choose their own password.
- Lost or expired link: run the command again and deploy.
- Forgotten password: `pnpm grant-admin --env <stage> --email <email> --reset`, then deploy. Once the app runs, someone with People can issue a reset link there instead. A reset ends all of that person's sessions.

## 2. Theme, units and people

```
operator -> first account -> Theme -> People (units, people) -> Reports (co-authors, reviewers)
```

1. **Theme.** Set the organisation's name, logo, colours, fonts, and the PDF header and footer. The screen previews an app page and a sample PDF, and refuses colours that are hard to read. Logos are uploaded in the app by the organisation's own people; they never go in the repository.
2. **People.** Create a unit for each group of authors, then add people: an e-mail, a name, the unit they write reports in, and any of People, Theme and Templates. Quoroom sends no e-mail, so for a new person the screen shows an activation link to hand over.
3. **Reports, *Reviewers and committees*.** Authors invite co-authors, register reviewers and group them into committees, each new person getting an activation link from whoever invited them.

## 3. Rehearsal

Before real use starts, run the whole path once with invented people. The automated rehearsal (`pnpm rehearsal`, see [`development.md`](development.md)) drives the app through the web UI: a report from draft to archived, reminders, a deadline and a committee decision. It only runs against a local host or a Cloudflare test environment, on a fresh target with short reminder timings. Delete its admin link file afterwards.

## 4. Backups

- **Cloudflare.** D1 Time Travel restores the database to any minute of its recent history. Nothing needs setting up, and nothing is copied out. Use Wrangler, Cloudflare's CLI, logged in to the same account:
  ```sh
  pnpm dlx wrangler@4.161.0 login
  pnpm dlx wrangler@4.161.0 d1 list                          # the database's name
  pnpm dlx wrangler@4.161.0 d1 time-travel info <database>   # note the bookmark before a risky change
  pnpm dlx wrangler@4.161.0 d1 time-travel restore <database> --timestamp=<RFC 3339 time>
  ```
- **OpenOrange.** The database is a Rivet Actor. Back it up with the cluster's own tools. This repository has no backup step for it.
- **Your own server.** Stop the server and copy its data directory to storage the organisation controls.

A restore replaces the whole database with its state at that time, so everything written since is lost for every report. Tell the users first. Restore only after a fault that damaged data, never to undo one person's edit: drafts, revisions and the audit log already keep every version.

## 5. Export

There is no export of the database. Authors keep their own copy: on the report's **Downloads** page, *Download all* builds one zip in the browser, with every draft and revision as PDF and the approval record. Reviewers can download the revisions they were sent. Before a deployment is deleted, the authors download what they need; deleting it (`pnpm cloudflare:destroy <stage>` on Cloudflare) removes its database.

## 6. When something fails

**Look without reading data first.**

| Check | How |
| --- | --- |
| The app and API respond | `pnpm smoke <address>`. Reads no data. |
| Errors | The host's logs. They hold errors and counts, never request bodies or report text. On Cloudflare, use the Worker's *Logs* in the dashboard. New kinds of error can also reach you by e-mail if the alerts stack is deployed ([`hosting.md`](hosting.md)). |
| Usage | The host's usage pages. A reached free-plan limit pauses the Worker until the daily reset. |

**Reproduce with invented data.** Run the rehearsal or the browser tests ([`development.md`](development.md)) on a test environment or a local host. The browser tests need Chromium.

**Roll back the code.** Migrations only ever add, so an earlier commit runs on the current database:

```sh
git switch --detach <last good commit>
pnpm install
pnpm cloudflare:plan <stage>    # expect an update of the Worker only
pnpm cloudflare:deploy <stage>
git switch -                    # back to the branch, then fix and deploy again
```

**Roll back data** only from a backup, after a fault that damaged data.
