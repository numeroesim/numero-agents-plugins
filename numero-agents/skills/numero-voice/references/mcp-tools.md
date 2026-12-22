# Numero MCP tools

All 47 tools of the Numero MCP server, with their inputs.
A star marks an input that is required.

Phone numbers are in international format: `+`, the country code, then the number.
A tool that is refused answers with `error` and `status_code`: tell the user the reason, and do not try another way.

## Take and place calls

| Tool | Inputs | What it does |
|---|---|---|
| `wait_for_caller` | `timeout_s` | Wait for the next event: `call_started`, `caller_said`, `caller_pressed` or `call_ended`. `{"event": "none"}` means call it again. At most 50 s. |
| `reply` | `call_id`*, `text`*, `end_call`, `transfer`, `interim`, `digits`, `transfer_to` | Say something to the caller. `end_call` hangs up after it, `transfer` hands over to staff, `interim` keeps the turn open, `digits` presses keys. |
| `place_call` | `to`*, `purpose`*, `from_number`, `outcome`, `voicemail_message`, `record`, `caller_id` | Call a number. Needs calls out to be on for the account. `outcome=true` writes a result when it ends. |
| `end_call` | `call_id`* | Hang up now, with no goodbye. |
| `web_call` | none | A link the user opens to talk to the agent from a browser. Works once, for 2 minutes. |

## Look at calls

| Tool | Inputs | What it does |
|---|---|---|
| `active_calls` | none | Calls in progress. |
| `list_calls` | `limit`, `cursor` | Past calls, newest first. Never the words. |
| `get_call` | `call_id`*, `wait_s` | One call: status, outcome, and the words if the account keeps them. `wait_s` waits for it to end. |
| `live_call` | `call_id`*, `after` | What is being said on a call in progress. Needs the live view on. |
| `get_recording` | `call_id`* | A 5-minute link to the audio, when recording is on. |
| `call_stats` | `days` | Answered calls, reply delay and how calls ended, over 1 to 90 days. |

## Agents and voices

| Tool | Inputs | What it does |
|---|---|---|
| `list_agents` | `limit`, `cursor` | The agents and the numbers each one answers. |
| `get_agent` | `agent_id`* | One agent's settings. |
| `create_agent` | `name`*, `fields` | New agent. `fields` holds the other settings, such as language and link. |
| `update_agent` | `agent_id`*, `fields`* | Change only the settings given in `fields`. |
| `delete_agent` | `agent_id`* | Delete an agent for good. Ask first. |
| `attach_agent_number` | `agent_id`*, `number`* | Make an agent answer a number. The number leaves the agent it was on. |
| `detach_agent_number` | `agent_id`*, `number`* | Take a number off an agent. |
| `list_voices` | none | The voices calls can use. |
| `set_voice` | `voice_id`* | Choose the account's voice. An empty id means the default. |

## Numbers and money

| Tool | Inputs | What it does |
|---|---|---|
| `list_numbers` | `external_id` | The account's numbers, and whether it may call out. |
| `get_number` | `number_id`* | One number: its agent, calls and settings. |
| `available_numbers` | `country`*, `type`, `limit` | Numbers for sale in a country, with prices. |
| `lookup_number` | `number`* | Country, type and carrier of any number. Off until Numero sets up a provider. |
| `quote_number` | `country`*, `category`, `number`, `area_id`, `period_months` | The price of a number. **Main key only.** |
| `buy_number` | `quote_id`*, `confirm_token`*, `auto_renew` | Buy a quoted number. Takes money. **Main key only.** |
| `release_number` | `number`*, `confirm`* | Stop a number at the end of its period, with no refund. **Main key only.** |
| `get_balance` | none | The balance, and what agents may still spend. |
| `list_invoices` | `limit`, `cursor` | Invoices from Numero, for a linked account. |

## Messages, contacts and blocked callers

| Tool | Inputs | What it does |
|---|---|---|
| `send_message` | `to`*, `text`*, `channel` | Send one text. Costs credit. Ask first. |
| `list_messages` | `limit`, `cursor` | Past messages as numbers only, and which channels are on. |
| `list_contacts` | `q`, `limit`, `offset`, `cursor` | Search the address book. |
| `get_contact` | `contact_id`* | One contact. |
| `add_contact` | `name`, `phone_number`, `email`, `notes` | Add a contact. |
| `update_contact` | `contact_id`*, `name`, `phone_number`, `email`, `notes` | Change a contact. An empty value clears a field. |
| `delete_contact` | `contact_id`* | Delete a contact for good. Ask first. |
| `list_blocked_callers` | `q`, `limit`, `cursor` | Blocked callers and notes. |
| `block_caller` | `phone_number`*, `on_number`, `note` | Hang up on a caller before the agent hears them, at no charge. |
| `unblock_caller` | `blocked`* | Remove a block, by its id or the caller's number. |

## Account and webhooks

| Tool | Inputs | What it does |
|---|---|---|
| `check_readiness` | none | What would stop a call, and how to fix it. Start here. |
| `account` | none | Settings, limits and credit. |
| `usage` | none | This month's calls, minutes and spend. |
| `service_status` | none | Whether Numero is up. |
| `test_webhook` | none | Send a signed test event to the webhook now. |
| `webhook_deliveries` | `limit`, `cursor` | The last delivery attempts. |
| `webhook_event_types` | none | The events a webhook can get. |
| `webhook_stats` | `hours` | Attempts, failures and speed, per hour. |

## What a browser sign-in cannot do

Signing in from the browser gives every tool except the three marked **Main key only**.
The user buys and releases numbers in the console, or connects with the account's main key.
Even with that key, these three work only while the owner has turned on spending by agents.
