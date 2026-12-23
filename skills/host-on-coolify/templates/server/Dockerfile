# <name> as one container: the Effect server and the built page, on Bun.
#
# In Coolify, a new application from this repository:
#   Build Pack           Dockerfile
#   Base Directory       /
#   Dockerfile Location  /Dockerfile
#   Ports Exposes        3000
#   Domains              https://<domain>
#   Healthcheck          disabled (the image has its own)
#   Storage              directory mount /srv/<name>/data -> /data, owned by 10001
#   Variables            <NAME>_TRUST_PROXY=true, runtime only

FROM debian:trixie-<YYYYMMDD>-slim@sha256:<digest> AS base

# The pinned Bun, checked against its hashes.
FROM base AS bun
RUN apt-get update \
  && apt-get install --yes --no-install-recommends ca-certificates curl unzip \
  && rm -rf /var/lib/apt/lists/*
COPY scripts/ci-install-bun.sh scripts/bun-runtimes.sha256 /pins/
RUN sh /pins/ci-install-bun.sh /opt/bun

# Only what `bun install` reads, so that a change to the source alone reuses
# the install.
FROM base AS manifests
COPY . /src
RUN cd /src \
  && mkdir /manifests \
  && find . -type f \( -name package.json -o -name bun.lock -o -name bunfig.toml \) \
    -exec cp --parents {} /manifests \;

# `bun run build` writes dist/web (static files) and dist/server/main.js (the
# server and its dependencies in one file).
FROM base AS build
COPY --from=bun /opt/bun /usr/local/bin
WORKDIR /src
COPY --from=manifests /manifests ./
RUN bun install --frozen-lockfile --ignore-scripts --filter './apps/*'
COPY . .
RUN bun run build

FROM base
COPY --from=bun /opt/bun/bun /usr/local/bin/bun
# A fixed user id, so that a folder on the host can be given to it.
RUN groupadd --gid 10001 app \
  && useradd --uid 10001 --gid app --no-create-home --home-dir /nonexistent \
    --shell /usr/sbin/nologin app \
  && install --directory --owner=app --group=app /data
WORKDIR /app
COPY --from=build /src/dist ./
ENV NODE_ENV=production \
  BUN_RUNTIME_TRANSPILER_CACHE_PATH=0 \
  <NAME>_HOST=0.0.0.0 \
  <NAME>_PORT=3000 \
  <NAME>_WEB_DIR=/app/web \
  <NAME>_DATA_DIR=/data
USER app
EXPOSE 3000
# Bun makes the request: the image has no curl or wget.
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD ["bun", "-e", "const r = await fetch(`http://127.0.0.1:${process.env.<NAME>_PORT}/api/health`); process.exit(r.ok ? 0 : 1)"]
CMD ["bun", "/app/server/main.js"]
