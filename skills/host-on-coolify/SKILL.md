---
name: host-on-coolify
description: How we host sites and web apps on Coolify from a Dockerfile (nginx for static Astro sites, Bun for an Effect server or a TanStack Start app), with templates to copy and the Coolify settings that go with them. Use whenever you deploy or host a project, write or change a Dockerfile, .dockerignore, nginx.conf or container health check, or set up a domain, environment variables, storage or a database on Coolify.
---

# Host on Coolify

Coolify builds an image from a Dockerfile in the repository, runs it, and
puts its proxy in front, which ends TLS. Everything about how a project runs
is in the repo; the dashboard only gets the few settings listed at the top
of the Dockerfile. No Nixpacks, no Compose file for production, no registry.

What to build with is the `stack` skill. An existing project keeps the
image it has unless asked to move.

## Pick the image

| What it is | Serves it | Port | Copy |
|---|---|---|---|
| Static site: Astro, with the docs at `/docs/` | nginx | 80 | [templates/static](templates/static) |
| Web app with an Effect server | The server, on Bun, which also serves the built page | 3000 | [templates/server](templates/server) |
| TanStack Start app with no Effect server | Its Nitro server, on Bun | 3000 | [templates/start](templates/start) |

Web page and API are one container on one origin, never two applications.

Copy the folder, then fill in every `<placeholder>` and remove what the
project doesn't have (docs, installer, data folder). The first two also need
[ci-install-bun.sh](templates/ci-install-bun.sh) and
[bun-runtimes.sha256](templates/bun-runtimes.sha256) in `scripts/`, unless
the repo already has them somewhere: then use those.

**Where it goes:** an image of one app sits in that app's folder
(`apps/marketing/Dockerfile`); an image of the whole repo sits at the root.
The build context is the repository's root either way, because the lockfile
is there. `Dockerfile.dockerignore` stays beside its Dockerfile (BuildKit
finds it by name), so two images in one repo can each have their own.

## What every image does

- **Pinned base images:** tag and digest, at least 14 days old like any
  other dependency, with amd64 and arm64. Get the digest with
  `docker buildx imagetools inspect <image>:<tag>`; never type one from
  memory.
- **The same Bun and Node as CI.** `ci-install-bun.sh` checks Bun against
  its SHA-256, so one file pins it for CI and the image. The pinned Bun is
  the glibc build: Debian, not Alpine, wherever that script runs.
  `templates/start` uses the `oven/bun` Alpine image by digest instead; keep
  its version equal to `packageManager`.
- **Install before source.** The manifests and lockfile are copied and
  installed first, so changing a page reuses that layer. Always
  `--frozen-lockfile --ignore-scripts`.
- **An allowlist for the context.** The ignore file starts with `*` and
  names what comes back, so secrets, data and git history can't get in. A new
  file the build reads has to be added there.
- **A small last stage:** only the built output, no sources or
  `node_modules`. Bun runs as a user that isn't root and listens on
  `0.0.0.0`.
- **Its own `HEALTHCHECK`,** with a tool the last stage really has:
  `wget` on Alpine, `bun -e` with `fetch` on Debian slim. A server answers
  `GET /api/health` without a login. It says that the server works;
  missing data is reported in the body, not as a failure, because the proxy
  stops sending visitors to an unhealthy container.
- **No secret at build time:** not in `ARG`, `ENV` or a copied file. They
  stay readable in the image.

For nginx, keep every `add_header` at the server level: a block with its own
drops the inherited ones. Hashed `_astro/` files are cached for a year,
everything else is `no-cache` and checked by ETag.

## Settings in Coolify

Write the ones that apply in the comment at the top of the Dockerfile, so
the application can be made again from the repo alone.

| Setting | Value |
|---|---|
| Source | The GitHub App, with access to this repository only |
| Build Pack | Dockerfile |
| Base Directory | `/` |
| Dockerfile Location | `/Dockerfile` or `/apps/<app>/Dockerfile` |
| Ports Exposes | The port in `EXPOSE`; the proxy sends visitors there |
| Port Mappings | Empty: a mapped port skips the proxy and turns off rolling updates |
| Domains | `https://<domain>`; remove the generated `sslip.io` one |
| Healthcheck | Disabled: when enabled it replaces the image's own, and needs `curl` or `wget` in the image |
| Build arguments | Managed manually in Dockerfile |
| Auto deploy | On push when CI tests `main`; otherwise manual, after `bun run verify` |
| Watch Paths | One pattern per line, what the image is built from: the same list as the ignore file, folders with `/**` |
| Preview Deployments | Off, unless asked for |

- **Environment variables:** make each one runtime only. A new variable is
  also available during the build by default, which puts it in the image's
  build arguments. Fixed values (host, port, folders) are `ENV` in the
  Dockerfile; only secrets and what differs per deployment go in Coolify.
- **Behind the proxy** the server sees the proxy's address for everyone. If
  it limits or logs by address, read `X-Forwarded-For`, but only when a
  `<NAME>_TRUST_PROXY` setting says so (off by default, `true` on Coolify).
- **Not public yet:** turn on HTTP Basic Authentication and set the domain to
  Noindex before the first deploy, then check that `/api/health` answers `401`
  from outside. Noindex alone protects nothing.

## Data

Nothing written inside the container survives a deploy.

- **Files and SQLite:** a directory mount from `/srv/<name>/data` on the
  server to `/data`, created first for the image's user:
  `install -d -o 10001 -g 10001 -m 755 /srv/<name>/data`. Not a volume: a
  known path can be copied to and backed up. To replace a file, copy it under
  another name and rename it.
- **Postgres:** a Coolify PostgreSQL resource in the same project, the same
  major version as in development, reached through its internal URL in
  `DATABASE_URL`. It is never exposed to the internet.
- **Migrations** run when the container starts, before the server, which
  then takes over the process (`exec`). During a rolling update the old
  version still runs on the new schema, so a migration only adds; remove
  things one deploy later.
- **Backups** go to S3-compatible storage off the server. Restore one before
  relying on them.

## Before calling it done

1. Build it and run it, from a clean checkout so nothing untracked helps:

   ```sh
   docker build -t <name> -f <path to Dockerfile> .
   docker run --rm --name <name> -p 127.0.0.1:8080:<port> <name>
   ```

2. `docker ps` shows `(healthy)`, and `docker stop` returns in a second or
   two, not ten.
3. With curl: the page, an unknown address (404), and a hashed asset. For a
   static site also `/docs` (redirects to `/docs/`, without a host or port)
   and `/install.sh` (`text/plain`).
4. Change one source file and build again: `bun install` says `CACHED`.
5. After the deploy, the same requests against the real domain.

If there is no Docker here, say that the image wasn't built. Creating the
application and changing DNS is for the user, unless they gave you access:
end with the settings to enter.

## When it fails on Coolify

| What you see | Look at |
|---|---|
| "No available server" or a 404 from the proxy | The container is unhealthy, or Coolify's own Healthcheck is on |
| Healthy, but a gateway error | Ports Exposes differs from the port, or the server listens on `127.0.0.1` |
| `COPY` can't find a file | It isn't in the ignore file's allowlist, or Base Directory isn't `/` |
| Lockfile is frozen but changed | A workspace's `package.json` isn't in the context |
| A push doesn't deploy | Watch Paths misses the file |
| Data is gone after a deploy | The mount is missing or has another destination |
| Permission denied in `/data` | The folder on the server doesn't belong to 10001 |
| The build is killed | Out of memory: stop something, or use a build server |

Labels move between Coolify versions; these are from its docs in December
2026. If one isn't there, check https://coolify.io/docs before guessing.
