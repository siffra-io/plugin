# Siffra plugin

This plugin lets your AI work in the workbook you have open in [Siffra](https://siffra.io), a spreadsheet you can arrange. The AI can read your cells, change them, add tables and check formulas while you watch.

**The Siffra app isn't released yet.** The plugin does nothing without it, so for now there is nothing to use it with.

## What it needs

- The Siffra app, on the same computer as your AI app.
- An open workbook.

The plugin starts a small program called `siffra-mcp`, which will come with the Siffra app. It isn't in this repository.

## Install

Start a new session in your AI app afterwards.

**Claude Code**

```
claude plugin marketplace add siffra-io/plugin
claude plugin install siffra@siffra
```

**Codex**

```
codex plugin marketplace add siffra-io/plugin
codex plugin add siffra@siffra
```

**Both at once**, if you have Node:

```
npx plugins add siffra-io/plugin
```

This tool isn't ours. It installs to every AI app it finds and supports. We have used the plugin only in Claude Code and Codex.

## Remove

**Claude Code**

```
claude plugin uninstall siffra@siffra
claude plugin marketplace remove siffra
```

**Codex**

```
codex plugin remove siffra@siffra
codex plugin marketplace remove siffra
```

## What happens to your data

What your AI reads in your workbook goes to the company that runs your AI, under its terms. The plugin sends nothing to us.

## If it doesn't start

Open the Siffra app, then start a new session in your AI app. Claude Code waits 15 minutes before it tries again after a failed start. To skip the wait, type `/mcp` there, choose siffra, and choose Reconnect.

## What's in here

| Path                                    | What it is                                                          |
| --------------------------------------- | ------------------------------------------------------------------- |
| `siffra/plugin.json`, `siffra/mcp.json` | The plugin in the [Agent Plugins](https://agent-plugins.org) format |
| `siffra/.claude-plugin/`                | The same for Claude Code                                            |
| `siffra/skills/siffra/SKILL.md`         | What your AI is told about working in Siffra                        |
| `.claude-plugin/`, `.agents/plugins/`   | The lists that the install commands read                            |

## Licence

The files in this repository are under the [MIT licence](LICENSE). The Siffra app isn't part of this repository or its licence.
