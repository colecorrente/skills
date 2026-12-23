# <domain>: a static site, built with `bun run site:build`, served by nginx.
#
# In Coolify, a new application from this repository:
#   Build Pack           Dockerfile
#   Base Directory       /
#   Dockerfile Location  /apps/marketing/Dockerfile
#   Ports Exposes        80
#   Domains              https://<domain>
#   Healthcheck          disabled (the image has its own)
#   Watch Paths          one per line, the same list as Dockerfile.dockerignore:
#     package.json
#     bun.lock
#     bunfig.toml
#     tsconfig.json
#     apps/*/package.json
#     packages/*/package.json
#     scripts/ci-install-bun.sh
#     scripts/bun-runtimes.sha256
#     scripts/install.sh
#     apps/docs/**
#     apps/marketing/**
# No variables and no storage.

FROM node:<version>-trixie@sha256:<digest> AS base

# Only what `bun install` reads, so that a change to a page reuses the install.
FROM base AS manifests
COPY . /src
RUN cd /src \
  && mkdir /manifests \
  && find . -type f \( -name package.json -o -name bun.lock -o -name bunfig.toml \) \
    -exec cp --parents {} /manifests \;

FROM base AS build
COPY scripts/ci-install-bun.sh scripts/bun-runtimes.sha256 /pins/
RUN sh /pins/ci-install-bun.sh /usr/local/bun
ENV PATH=/usr/local/bun:$PATH
WORKDIR /src
COPY --from=manifests /manifests ./
RUN bun install --frozen-lockfile --ignore-scripts --filter ./apps/marketing --filter ./apps/docs
COPY . .
RUN bun run site:build

FROM nginx:<version>-alpine-slim@sha256:<digest>
COPY apps/marketing/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/apps/marketing/dist /srv/site
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1
