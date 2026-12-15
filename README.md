# Lean Ladder

Coding skills for Claude that make it write the **smallest change that fully
solves the task**: reuse what the codebase, the standard library and your
existing dependencies already do, skip what nobody asked for, and say what was
skipped and what's risky.

Tuned for **Java + Spring Boot, Python, SQL and React** (with your project's
component library). Based on [Ponytail](https://github.com/DietrichGebert/ponytail) (MIT).

## What's inside

One plugin, `lean-ladder`, with six skills:

| Skill | What it does | Say |
|---|---|---|
| `lean-ladder` | The lazy-senior-dev mode itself. Levels: lite / full (default) / ultra. | "be lazy", "yagni", "lean ultra" |
| `lean-ladder-review` | Plain-English review of a change: bugs, security, load, missing tests, speed, bloat. Takes GitHub or Bitbucket PR links. | "review this", "review my PR" |
| `lean-ladder-audit` | The same review for a whole repo, ranked, max 20 findings. | "audit this codebase", "find bloat" |
| `lean-ladder-debt` | Lists every `lean:` shortcut comment as a debt ledger. | "lean debt", "list the shortcuts" |
| `lean-ladder-task-to-pr` | Task → branch → code → tests → PR → review rounds until clean. GitHub, Bitbucket Cloud, Bitbucket Data Center. Only runs when asked by name. | "lean-ladder task to PR" |
| `lean-ladder-help` | Quick reference card. | "lean-ladder help" |

In Claude Code, plugin skills can also be run as slash commands, e.g.
`/lean-ladder:lean-ladder-review`.

## Install in Claude Code

You need `git` and read access to this repo.

**From GitHub** (inside a Claude Code session):

```
/plugin marketplace add YOUR-ORG/lean-ladder-plugin
/plugin install lean-ladder@lean-ladder-tools
```

**From Bitbucket or any other git host** — use the full URL (`owner/repo`
shorthand always means github.com):

```
/plugin marketplace add https://bitbucket.org/YOUR-WORKSPACE/lean-ladder-plugin.git
/plugin install lean-ladder@lean-ladder-tools
```

The same commands work from a shell as `claude plugin marketplace add ...` and
`claude plugin install ...`.

**Private repo?** Claude Code uses the git credentials already on your machine
and never prompts. Make sure a plain `git clone` of the repo works without
asking for a password first:

- SSH: key loaded in `ssh-agent`, host in `known_hosts`
  (e.g. `git@bitbucket.org:YOUR-WORKSPACE/lean-ladder-plugin.git`).
- HTTPS: a stored credential in your git credential helper. On GitHub:
  `gh auth login` then `gh auth setup-git`. No GitHub SSH key? Set
  `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`.

### Turn it on for everyone working in a repo

From your shell, inside the project repo:

```
claude plugin marketplace add YOUR-ORG/lean-ladder-plugin --scope project
```

Commit the `.claude/settings.json` it writes. Teammates who trust the folder
get the marketplace registered automatically.

### Updates

Bump `version` in `plugins/lean-ladder/.claude-plugin/plugin.json` on every
release — users don't get new commits until the version changes. Users pull
updates with `/plugin marketplace update lean-ladder-tools`, or turn on
auto-update under **Marketplaces** in `/plugin`.

## Use in the Claude app (claude.ai / desktop)

Zip each skill folder on its own and upload it as a skill (if your
organization allows custom skills):

```bash
cd plugins/lean-ladder/skills
for d in */; do (zip -qr "../../../${d%/}.skill" "$d"); done
```

## Use in other tools (Cursor, Copilot, Windsurf, ...)

Each `plugins/lean-ladder/skills/*/SKILL.md` is plain markdown. Paste
`lean-ladder/SKILL.md` into that tool's rules file (e.g. `.cursor/rules/`,
`.github/copilot-instructions.md`, `AGENTS.md`).

## Bitbucket setup for task-to-PR

`lean-ladder-task-to-pr` posts on your PRs, so it needs access:

| Host | Set these in your shell |
|---|---|
| GitHub | `gh auth login` |
| Bitbucket Cloud | `BITBUCKET_EMAIL` (Atlassian email) and `BITBUCKET_API_TOKEN` (Atlassian API token with Bitbucket repository + pull request read/write scopes; app passwords no longer work) |
| Bitbucket Data Center | `BITBUCKET_URL` and `BITBUCKET_TOKEN` (HTTP access token; resolving threads needs 8.9+) |

Never commit tokens to this repo.

## Layout

```
.claude-plugin/marketplace.json          # the catalog Claude Code reads
plugins/lean-ladder/.claude-plugin/plugin.json
plugins/lean-ladder/skills/<skill>/SKILL.md
```

Check changes before pushing: `claude plugin validate .`

## License

MIT. Lean Ladder is adapted from Ponytail by Dietrich Gebert; see `LICENSE`.
