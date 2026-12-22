---
description: Set up your phone agent step by step, from sign-in to a first test call
argument-hint: "[what the agent is for]"
---

Help the user get their first call working. What the agent is for: $ARGUMENTS

1. Run `account`. If the Numero server asks for sign-in, tell the user to open `/mcp`, choose the Numero server and
   sign in from the browser with their Numero Agents account, then run this command again. Never ask for a key or
   a password in the chat.
2. Run `list_numbers` and `list_agents`, and say in one or two lines what the account already has. If you do not know
   what the agent is for, ask.
3. No number yet: the user gets one in the console (Phone numbers). A browser sign-in cannot buy a number. Stop here
   until they have one.
4. No agent yet: ask what to call it and which language it speaks, then `create_agent(name, fields)` with
   `{"language": "...", "link": {"type": "mcp"}}`. That link makes Claude Code the one that answers.
5. The agent is there already: say that calls will reach Claude Code only while it is waiting for callers, and ask for a
   yes. Then `update_agent(agent_id, {"link": {"type": "mcp"}})`. Do this before step 6 even when the agent already
   shows `mcp`: it may only borrow the account's connection, and Numero then refuses to put a number on it.
6. `attach_agent_number(agent_id, number)` if the number is not on that agent. If another agent answers it now, say
   so and ask first: the number leaves that agent.
7. Read the agent's `greeting` and `filler` with `get_agent(agent_id)`, and offer to change one that would sound wrong:
   - a greeting that sounds like a real person ("this is Sara"): callers have just heard that they are talking to an
     AI, so suggest the business's name or "Thanks for calling. How can I help?";
   - a greeting or filler (what callers hear while a reply is slow) that is not in the agent's `language`.
   Show the new words, and after a yes save them with `update_agent(agent_id, {"greeting": "...", "filler": "..."})`.
8. Offer a voice that suits the language, from `list_voices`. Set it on this agent only, with
   `update_agent(agent_id, {"tts_voice": "..."})`. `set_voice` changes the whole account: use it only if they ask for that.
9. Offer hand-off: "If a caller asks for a person, which phone should ring?" It must be a real phone, not a Numero Agents
   number. After a yes, `update_agent(agent_id, {"handoff_number": "+..."})`. If they do not want it, go on.
10. `check_readiness`, told as in `/numero-agents:readiness`.
11. When it is ready, suggest `/numero-agents:answer-calls` and a call to the number from their own phone.

Change only what the user agreed to. At the end, list what you changed and how to undo it.
