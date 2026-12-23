# numero-agents: the Numero Agents plugin for Claude Code

Gives Claude Code a real phone number. Numero runs the line and the voice; Claude only reads and writes text,
through the hosted Numero MCP server. The plugin installs three things at once:

- the MCP server `numero` (`https://phone-agents.numeroesim.com/mcp`, HTTP transport);
- the skill `numero-voice` (when and how to answer calls well);
- six commands, from guided setup to answering calls.

Placing calls works on accounts where Numero has turned calls out on, to the countries it allows. On any other account, `/numero-agents:call` says so and stops.

## Install

```text
/plugin marketplace add numeroesim/numero-agents-plugins
/plugin install numero-agents@numero-agents
```

Then, in Claude Code:

1. Type `/mcp`, choose the Numero server and sign in from the browser with your Numero Agents account.
2. Run `/numero-agents:setup`. It checks your number and agent, and helps you fix what is missing.
3. Run `/numero-agents:answer-calls`, then call your number.

## Commands

| Command | What it does |
|---|---|
| `/numero-agents:setup` | Guides you from sign-in to a first test call |
| `/numero-agents:answer-calls` | Waits for callers and answers them until you say stop |
| `/numero-agents:call` | Places one call, after you confirm the number and purpose |
| `/numero-agents:message` | Sends one text message, after you confirm it |
| `/numero-agents:calls` | Reports recent calls, usage and problems |
| `/numero-agents:readiness` | Checks whether the account can take calls, and how to fix it |

Calls are answered only while Claude Code is open and waiting for callers.

## Try asking

- "Set up my Numero agent for a dental clinic, in Arabic."
- "Wait for callers and answer questions about our opening hours."
- "How many calls did I get this week, and how did they end?"

## Signing in

The plugin holds no key and needs none: you sign in from the browser. See and remove its access in the console, under
Connected apps. `NUMERO_MCP_URL` points the plugin at another server (default `https://phone-agents.numeroesim.com/mcp`).

A browser sign-in cannot buy or release numbers: do that in the console. For scripts, or to let Claude buy numbers with
the account's main key, add the server yourself instead of using the plugin:

```bash
export NUMERO_API_KEY=nvb_...        # from the console: Settings, API keys
claude mcp add --transport http numero https://phone-agents.numeroesim.com/mcp \
  --header "Authorization: Bearer $NUMERO_API_KEY"
```

Claude Code saves that key in its own settings, so do this only on a computer you trust, and never in a shared project.

## The tools

The server lists 47 tools. Their inputs are in `skills/numero-voice/references/mcp-tools.md`, not repeated here:
`list_numbers`, `wait_for_caller`, `reply`, `place_call`, `call_stats`, `service_status`, `end_call`, `active_calls`,
`list_calls`, `get_call`, `get_recording`, `check_readiness`, `usage`, `account`, `list_voices`, `set_voice`,
`webhook_deliveries`, `test_webhook`, `live_call`, `web_call`, `list_blocked_callers`, `block_caller`,
`unblock_caller`, `list_agents`, `get_agent`, `create_agent`, `update_agent`, `delete_agent`, `attach_agent_number`,
`detach_agent_number`, `list_contacts`, `get_contact`, `add_contact`, `update_contact`, `delete_contact`,
`get_number`, `available_numbers`, `send_message`, `list_messages`, `webhook_event_types`, `webhook_stats`,
`quote_number`, `buy_number`, `release_number`, `get_balance`, `lookup_number` and `list_invoices`.
`quote_number`, `buy_number` and `release_number` spend from the Numero balance: they need the account's main key
and are refused until the owner turns spending by agents on (off by default, within its monthly limit);
`get_balance` shows the balance and what agents may still spend. API keys (`/v1/api-keys`) stay REST only.
`lookup_number` answers once Numero sets up a lookup provider, and `list_invoices` once Numero's invoices are on.

## Privacy

Call words stay between the caller, Numero and your agent: the plugin stores nothing, and lists of calls never carry
words. Every call opens by saying the caller is talking to an AI.
More: [Privacy](https://phone-agents.numeroesim.com/connect/docs/privacy).

## Licence

MIT, for the files of this plugin only (see `LICENSE`). The Numero service it connects to has its own
[terms](https://www.numeroesim.com/terms-and-conditions).
