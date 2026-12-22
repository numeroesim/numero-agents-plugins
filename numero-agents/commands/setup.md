---
description: Set up your phone agent step by step, from sign-in to a first test call
argument-hint: "[what the agent is for]"
---

Help the user get their first call working. What the agent is for: $ARGUMENTS

1. Run `account`. If the Numero server asks for sign-in, tell the user to open `/mcp`, choose the Numero server and
   sign in from the browser with their Numero Agents account, then run this command again. Never ask for a key or
   a password in the chat.
2. Run `list_numbers` and `list_agents`, and say in one or two lines what the account already has.
3. No number yet: the user gets one in the console (Phone numbers). A browser sign-in cannot buy a number. Stop here
   until they have one.
4. No agent yet: ask what to call it and which language it speaks, then `create_agent(name, fields)` with
   `{"language": "...", "link": {"type": "mcp"}}`. That link makes Claude Code the one that answers.
5. An agent that answers another way: say that switching it means calls reach Claude Code only while it is waiting for
   callers. Ask for a yes, then `update_agent(agent_id, {"link": {"type": "mcp"}})`.
6. `attach_agent_number(agent_id, number)` if the number is not on that agent. If another agent answers it now, say
   so and ask first: the number leaves that agent.
7. Offer a voice: `list_voices`, then `set_voice(voice_id)` with the one they pick.
8. `check_readiness`. For each check that failed, tell the user its `fix`.
9. When it is ready, suggest `/numero-agents:answer-calls` and a call to the number from their own phone.

Change only what the user agreed to.
