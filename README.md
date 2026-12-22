# skills

Agent skills for everyday coding work, in the [Agent Skills](https://agentskills.io)
format, so any agent that reads skills (Claude Code, Codex, Cursor, ...) can use them.

| Skill | What it's for |
|---|---|
| [commit](skills/commit/SKILL.md) | Small Conventional Commits that end with a `Decisions:` section |
| [stack](skills/stack/SKILL.md) | The default stack for new TypeScript projects: Bun, Effect, oxlint, oxfmt, Vitest, TanStack Start |
| [install-script](skills/install-script/SKILL.md) | A curl-pipe-sh `install.sh` for release binaries, and the scripts around it |
| [release-product](skills/release-product/SKILL.md) | Signing, notarizing, publishing and updating Mac apps and CLIs |

## Install

For every project on this machine:

```sh
bunx skills add colecorrente/skills -g
```

Or just one skill, into the current project:

```sh
bunx skills add colecorrente/skills --skill commit
```

`bunx skills update -g` pulls in newer versions later.
