# <domain>: a TanStack Start app on its own Nitro server, on Bun.
# Needs `nitro({ preset: "bun" })` in vite.config.ts.
#
# In Coolify, a new application from this repository:
#   Build Pack           Dockerfile
#   Base Directory       /
#   Dockerfile Location  /Dockerfile
#   Ports Exposes        3000
#   Domains              https://<domain>
#   Healthcheck          disabled (the image has its own)

FROM oven/bun:<version>-alpine@sha256:<digest> AS base
WORKDIR /app

FROM base AS build
COPY package.json bun.lock bunfig.toml ./
RUN bun install --frozen-lockfile --ignore-scripts
COPY . .
RUN bun run build

# .output holds the server, its dependencies and the static files.
FROM base
ENV NODE_ENV=production \
  HOST=0.0.0.0 \
  PORT=3000
COPY --from=build /app/.output ./.output
USER bun
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q -O /dev/null "http://127.0.0.1:${PORT}/" || exit 1
CMD ["bun", ".output/server/index.mjs"]
