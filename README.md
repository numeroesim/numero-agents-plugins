# Numero Agents plugins

Plugins that give your AI agent a real phone number with [Numero Agents](https://phone-agents.numeroesim.com/connect).

| Plugin | For | What it does |
|---|---|---|
| [`numero-agents`](numero-agents/README.md) | Claude Code | Answers calls on your Numero number, and helps you set up your agent |

## Install

In Claude Code:

```text
/plugin marketplace add numeroesim/numero-agents-plugins
/plugin install numero-agents@numero-agents
```

Then type `/mcp`, choose the Numero server, sign in from the browser and run `/numero-agents:setup`.

## Help

- [Guide](https://phone-agents.numeroesim.com/connect/guides/claude-code-skill)
- [Contact us](https://www.numeroesim.com/contact-us)
- Security problems: security@numeroesim.com

These files are copied here from Numero's own repository on each release, so a change made here is replaced by the next one.

## Licence

MIT, for the files in this repository only (see `LICENSE`). The Numero service has its own
[terms](https://www.numeroesim.com/terms-and-conditions).
