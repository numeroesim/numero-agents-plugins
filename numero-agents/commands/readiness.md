---
description: Check whether the account is ready to take calls and say what to fix
---

1. `service_status()`: is Numero up.
2. `check_readiness()`: every check, and the `fix` for each one that failed.
3. `list_numbers()`, `list_agents()` and `account()`: the numbers and who answers each one, whether calls out are on.

Tell the user in plain words what works, and for anything that does not, the one step that fixes it.
A `fix` may be written for developers, such as a `PATCH` request. Never show it like that: say what you can do for them, or
where it is in the console.

- No hand-off number: ask which phone should ring when a caller asks for a person, and offer to set it with
  `update_agent(agent_id, {"handoff_number": "+..."})`. This check looks at the account only: when the agent that answers
  has its own hand-off number, it is set, so do not report it as missing.
- No agent waiting: `/numero-agents:answer-calls` starts it.

Change nothing without a yes.
