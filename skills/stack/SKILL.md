---
name: stack
description: The default stack and repo conventions for new TypeScript projects (Bun, Effect, oxlint, oxfmt, Vitest, TanStack Start with shadcn on Base UI for web apps, Astro for static sites, Starlight docs, pinned dependencies). Use whenever you start a new project or package, add a web UI, a landing page or other static site, a docs site, a desktop app, a linter, formatter, test runner or dependency, or are about to choose a library or tool, even if the stack isn't mentioned.
---

# Stack

The defaults for a new project, so every project looks like the others and
nobody re-decides the basics. When another project already follows this
skill, copy its config files (`tsconfig.json`, `.oxlintrc.json`,
`.oxfmtrc.json`, `bunfig.toml`, `vitest.config.ts`) instead of writing new
ones.

A repo's own AGENTS.md wins where it differs, and an existing project keeps
what it has unless asked to move. Before adding anything not listed here,
say what and why.

## Defaults

| For | Use |
|---|---|
| Runtime, package manager, scripts | Bun (`bun`, `bunx`; not npm, npx or node) |
| Language | TypeScript, strict |
| Application code | Effect 4 with `@effect/platform-bun`; `effect/cli` for commands |
| Lint and format | oxlint and oxfmt |
| Tests | Vitest with `@effect/vitest`, fast-check for properties, Playwright for pages |
| Web app (an interactive UI) | TanStack Start, shadcn/ui `base-mira` on Base UI, Tailwind 4, lucide icons, Public Sans and Roboto Mono |
| Static site (landing page, marketing, blog) | Astro, static output, plain CSS, the same fonts |
| Desktop / Mac menu bar | Electron shell around the same web UI |
| Repo layout | Bun workspace with `apps/` and `packages/` |
| Docs | Short README, plus a Starlight (Astro) site in `apps/docs` |
| Shipping a CLI | `bun build --compile` binaries on GitHub releases, and an install script (the `install-script` skill) |

## What matters in each

- **TypeScript:** `strict`, `exactOptionalPropertyTypes`,
  `noUncheckedIndexedAccess`, `verbatimModuleSyntax`, `erasableSyntaxOnly`,
  `noEmit`. Bun runs the sources; `tsc` only checks them.
- **Effect is the backend, also when there is a web UI.** The page talks to
  it over an HTTP API; no second server framework (no Start server
  functions, no SSR at run time when the page is embedded in a binary). I/O
  goes through Effect's platform modules. Effect 4 is newer than most
  training data: check an API against the `.d.ts` files in
  `node_modules/effect` before using it.
- **oxlint:** `correctness` and `suspicious` are errors, plus
  `no-explicit-any` and `no-non-null-assertion`; run with `--deny-warnings`.
  Suppress one line at a time, with a reason.
- **oxfmt:** no semicolons, double quotes, width 100, trailing commas,
  sorted imports.
- **Tests:** next to the code (`*.test.ts`), as Vitest projects (`unit`,
  `integration`, `e2e`); `it.effect` for anything that runs an Effect. A
  test never touches the real home directory: point the tool at a temp
  directory.
- **Astro or TanStack Start:** pages people read are Astro; an app people
  work in (state, forms, live data from an API) is TanStack Start. What
  decides is the kind of page, not how it is hosted: a web app embedded in
  a binary also builds to static files (Start's SPA mode, `spa: { enabled:
  true }`) and is still TanStack Start. A project with both has two apps,
  `apps/web` and `apps/marketing`.
- **Static sites:** `output: "static"`, `.astro` components, and a plain
  `<script>` for the odd interactive part (a copy button, a demo). No
  React, shadcn or Tailwind there. Fonts are bundled as in the web app and
  nothing loads from another origin. Set `ASTRO_TELEMETRY_DISABLED=1` in
  every script that runs Astro. When the docs share the domain, build them
  with `base: "/docs"` and copy them into the site's `dist/`, so one
  folder is deployed.
- **Web app:** `components.json` with style `base-mira`, base colour
  neutral, CSS variables, and a small border radius (Small on
  shadcn/create, not Default; it sets `--radius`). Public Sans is the
  font for everything (`@fontsource-variable/public-sans`, Tailwind's
  `--font-sans`); Roboto Mono wherever text needs a monospace font
  (code, commands, keys: `@fontsource-variable/roboto-mono`,
  `--font-mono`).
  Both are bundled: nothing loads from the network. Light or dark follows
  the system.
- **Dependencies are a supply-chain risk:** few of them, and every entry in
  `dependencies` and `devDependencies` names one exact version
  (`"vite": "8.4.1"`), never `latest`, `^`, `~`, `*` or any other range: a
  range follows the newest release the next time the lockfile changes, a
  freshly compromised one included. A `bunfig.toml` makes `bun add` write
  exact versions and refuses releases younger than 14 days:

  ```toml
  [install]
  exact = true
  minimumReleaseAge = 1209600
  ```

  An exception is one exact `name@version` with an expiry date, never a
  bare package name. To move an existing project over, replace each
  specifier with the version already in `bun.lock` (`bun pm ls` lists
  them): `bun install` then only rewrites the specifiers in the lockfile,
  and `bun install --frozen-lockfile` still passes.
- **Layout:** a Bun workspace, with `"workspaces": ["apps/*",
  "packages/*"]` in the root `package.json`, from the first commit, even
  with one app. Everything that runs or ships is an app (`apps/cli`,
  `apps/web`, `apps/desktop`, `apps/marketing`, `apps/docs`); code more
  than one app uses is a package. The root holds the workspace and tooling config and the README.
- **Docs:** the README is the pitch, a screenshot or video, install,
  quickstart and contributing. A feature's documentation is a page under
  `apps/docs/src/content/docs/`, never a new README section. `AGENTS.md`
  holds the rules for working on the repo, with `CLAUDE.md` linked to it.
- **Repo:** Conventional Commits (the `commit` skill), gitleaks before
  commit and in CI, GitHub Actions.

## package.json scripts

The same names everywhere, so `bun run check` works in any repo:

| Script | Does |
|---|---|
| `check` | `tsc`, `oxlint --deny-warnings`, `oxfmt --check` |
| `format` | `oxfmt && oxlint --fix` |
| `test` | The unit tests |
| `build` | This machine's binary into `dist/` |
| `verify` | `bun install --frozen-lockfile`, `check`, `build`, every test: what CI runs |

Build, install and app scripts are in the `install-script` skill.
