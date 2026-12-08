<a href="https://www.upf.edu/"><img src="docs/assets/upf-logo.png" height="60" alt="Universitat Pompeu Fabra"></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://www.msf.org/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/msf-logo-dark.png"><img src="docs/assets/msf-logo.png" height="60" alt="Médecins Sans Frontières"></picture></a>

---

# Quoroom

#### A reporting system built for **Médecins Sans Frontières**, as the course project of **Project Management** at Universitat Pompeu Fabra, 2026

https://github.com/user-attachments/assets/44f4dc7b-ae2e-430b-b52f-62d26eb697aa

Quoroom lets a group reach a *quorum* on a report without having to meet in a *room*. Authors draft privately and share drafts, a committee reviews each revision in its own time before a deadline, and the report is approved, concluded and archived with its whole history. An asynchronous meeting room for any report that needs a committee's sign-off.

It was built together with MSF's Ethics & Behaviour Unit, its first user, and fits any MSF department or humanitarian organisation with the same kind of reporting.

Quoroom is built on the **CAFE stack** (Cloudflare, Alchemy, Foldkit, and Effect, introduced in 2026).


## What it does

The full feature set is demonstrated in the above video demo. We designed it as a general-purpose, async, structured reporting system, fitting the ethics unit's workflow and the two report templates they use.

Templates, roles and their permissions, units and the look (logo, colours, fonts, PDF header and footer) are data, set in the app. The ethics unit's two report templates ship as built-in templates that a template editor can copy and change.

- **Templates** with sections, numbered subsections, repeated entries, rich text, branching, a cover, contents and a conclusion step, built in a template editor.
- **Private drafting.** Each author works on an autosaved working copy and shares it as the next draft. Two drafts shared at once are compared item by item.
- **Names and redaction.** Authors list each person with every spelling of their name; reviewers who should not see names only ever receive the redacted text, produced on the server. Images stay withheld until an author marks them safe.
- **Review rounds.** A revision goes to a committee with a deadline. Reviewers comment on selected text or whole sections and approve, request changes or comment. Requests, reminders and outcomes arrive in an in-app inbox on Home. Sending them by e-mail, WhatsApp or another channel is an integration left to each deployment.
- **Closing.** A round is decided by its approval rule or its deadline. The report ends with a closing revision or on approval and is archived, read-only, with a status grid and an audit log. Any draft or revision downloads as a PDF, made in the browser and never stored.

## Read more

1. [Hosting](docs/hosting.md): Cloudflare, OpenOrange (AWS, Google Cloud, Azure or your own Rivet Engine) or your own server, with the first account, secrets and alerts.
2. [Operating](docs/operating.md): running a deployment with real reports, from the first account to backups and failures, and the pilot script.
3. [Architecture](docs/architecture.md): who Quoroom is for, the stack, how the code is laid out, and how versions share one database.
4. [Templates](docs/templates.md): building a template, and the two built-in ones.
5. [API](docs/api.md): the API contract, procedure by procedure, and the image route.

## Getting started

[**`docs/development.md`**](docs/development.md) covers running Quoroom on your machine, the scripts, and the tests.

```text
apps/web/          The web app (Foldkit), served by the same Worker
apps/api/          The Worker: the RPC API, authorization, redaction, the notification pass
packages/domain/   Pure rules: templates, the report flow, approval, redaction, the API contract
packages/pdf/      The PDF renderer, for the browser and Node
packages/e2e/      Browser tests and the rehearsal
infra/             Hosting on Cloudflare (Alchemy), OpenOrange and workerd
docs/              The guides above
```

## Licence

[MIT](LICENSE). The UPF and MSF logos belong to their owners and are shown only to credit the university and the partner organisation.
