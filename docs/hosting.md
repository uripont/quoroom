# Hosting

Quoroom runs the same way on every host: one Worker serves the web app and the API, one database holds the data, and a notification pass runs every minute. Choose the host by where the data has to live and what it costs.

| | Cloudflare | OpenOrange | Your own server |
| --- | --- | --- | --- |
| Runs on | Cloudflare's network | Rivet Cloud, your own cloud account, or a Rivet Engine you run | Any machine that runs `workerd` |
| Database | D1, in the EU | D1, as a Rivet Actor | SQLite in a local folder |
| Good for | A free, managed host | Keeping the data in the cloud and region you choose | A small or offline installation |
| Deploy with | `pnpm cloudflare:deploy` | `pnpm openorange deploy` | `pnpm workerd --mode pilot` |

Running a deployment day to day is in [operating.md](operating.md). How the parts fit together is in [architecture.md](architecture.md).

## Before you start

You need Node (the version named under `engines` in `package.json`) and pnpm, on macOS, Linux or Windows with WSL. Then run `pnpm install` in a clone of the repository. Secrets never go into the repository, a log, a URL or a chat; each host section says where its credentials live. For working on the code, see [development.md](development.md).

## What every deployment does

On its first start, the database gets its migrations and the built-in templates (see [templates.md](templates.md)). No demo data is loaded unless you ask for it.

### The first administrator

There is no sign-up page, and no password is ever printed. The operator makes the first account with `pnpm grant-admin`, which prints a one-time activation link, valid for 72 hours. Open the link, set a password, and invite everyone else from inside the app.

```sh
pnpm grant-admin --env <environment> --email <email> --name "<name>" --origin <app address>
pnpm grant-admin --env <environment> --email <email> --reset   # a new link for an account that already has a password
```

- `--env` is `quoroom` (or your stage name) on Cloudflare, `openorange` on OpenOrange, and `workerd` on your own server.
- `--origin` is the address of the app, so the printed link is complete. Give it on hosted deployments.
- The link takes effect on the next deploy or start, so grant the account before you deploy.

## 1. Cloudflare

Cloudflare fits the free plan, so no payment card is needed. When a daily limit is reached, the Worker pauses until the limit resets.

1. **Create a Cloudflare account** on the free plan, and open *Workers & Pages* once so the workers.dev subdomain exists. Choose the final name now: renaming it later breaks Alchemy's cached state.
2. **Connect Alchemy**. This keeps your credentials outside the repository:
   ```sh
   pnpm exec alchemy profile edit --add Cloudflare
   ```
3. **Grant the first administrator:**
   ```sh
   pnpm grant-admin --env quoroom --email <email> --name "<name>" --origin https://quoroom.<subdomain>.workers.dev
   ```
4. **Plan, then deploy:**
   ```sh
   pnpm cloudflare:plan
   pnpm cloudflare:deploy
   ```
5. **Check it:** `pnpm smoke https://quoroom.<subdomain>.workers.dev`, then open the activation link.

Another stage name, such as `pnpm cloudflare:deploy pilot`, gives a separate deployment with its own Worker and database. `pnpm cloudflare:destroy <stage>` deletes a stage and all its data.

## 2. OpenOrange

OpenOrange, by Rivet, runs Quoroom on Node.js. The same app can run on Rivet Cloud in a region you choose, in your own AWS, Google Cloud or Azure account, or on a Rivet Engine you host.

**To try it on your machine:**

```sh
pnpm grant-admin --env openorange --email <email> --name "<name>"
pnpm openorange dev        # then open http://127.0.0.1:8787 and the activation link
```

**On Rivet Cloud or your own cloud account:**

```sh
pnpm dlx open-orange@1.0.3 login
pnpm grant-admin --env openorange --email <email> --name "<name>" --origin <app address>
pnpm openorange deploy --cluster <cluster>
pnpm openorange database --cluster <cluster>
pnpm openorange deploy --cluster <cluster>
```

The first deployment needs all three deploy and database steps, in that order, so the notification pass starts. For a later version, run `database` first, then `deploy`. The cluster's region decides where the data lives. Other flags, such as `--org`, go to the OpenOrange CLI.

**On a Rivet Engine you run:** start the engine first, with an admin token and a `default` pool; Rivet's guides cover Docker Compose, Kubernetes and virtual machines. Grant the first administrator, then build the image and run it as a worker node.

```sh
pnpm openorange deploy --dry-run --outdir <folder>    # writes a Dockerfile and build context; calls no API
docker build --platform linux/amd64 -f <folder>/Dockerfile -t quoroom:<tag> <folder>/context
docker run -d --name quoroom -p 8080:8080 -e RIVET_ENDPOINT=https://default:<token>@<engine-host> quoroom:<tag>
RIVET_ENDPOINT=https://default:<token>@<engine-host> pnpm openorange database
docker restart quoroom                                # first deployment only
```

The image holds no secrets, so push it to any registry your nodes can reach. Each node logs a `notification_pass` line every minute; if none appear, restart the nodes.

## 3. Your own server: workerd

`workerd` is Cloudflare's open-source runtime. It runs the same Worker code as Cloudflare, with a SQLite database in a local folder instead of D1.

```sh
pnpm grant-admin --env workerd --email <email> --name "<name>"
pnpm workerd --mode pilot          # http://127.0.0.1:8787, then open the activation link
```

`--mode pilot` is for real use: the templates and the first account only. Without it, you also get demo data and the accounts from `pnpm users:add`.

**Notifications.** `workerd` runs no Cron Trigger, so a cron job on the host calls `/api/tick`. Set a secret, then add the cron line:

```sh
openssl rand -hex 24 > ~/.quoroom-tick-secret && chmod 600 ~/.quoroom-tick-secret
TICK_SECRET=$(cat ~/.quoroom-tick-secret) pnpm workerd --mode pilot
```

```crontab
* * * * * curl -fsS -X POST -H "Authorization: Bearer $(cat $HOME/.quoroom-tick-secret)" http://127.0.0.1:8787/api/tick >/dev/null
```

Without `TICK_SECRET`, `/api/tick` does not exist. Without the cron job, requests and reminders are only noticed when someone opens the report.

`workerd` listens on `127.0.0.1` only. Put your own HTTPS proxy in front of it before anyone else uses it.

## The course's demo stack

The course's demo stack is offline. It was taken down after the course, so no Quoroom deployment from this repository is online. A deployment for real use does not need it.

## Pitfalls

- **The first plan creates Alchemy's state store**, a Worker called `alchemy-state-store`.
- **`deploy` needs `--yes` without a terminal:** `pnpm cloudflare:deploy --yes`.
- **"OwnedBySomeoneElse: Cannot adopt resource"** means a Worker with that name already exists. Choose another stage.
