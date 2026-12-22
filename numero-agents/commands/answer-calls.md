---
description: Wait for callers on your Numero number and answer them until you are told to stop
argument-hint: "[what to help callers with]"
---

Answer phone calls on the account's Numero number. What to help callers with: $ARGUMENTS

1. Run `check_readiness` first. If a check fails, tell the user its `fix` and stop.
2. Loop: `wait_for_caller(timeout_s=50)`. `{"event": "none"}` means nothing happened: call it again.
3. On `call_started`, greet the caller. On `caller_said`, answer with `reply(call_id, text)` within a few seconds.
   Before slow work, send `reply(call_id, "One moment", interim=true)` first.
4. Write for the ear: one to three short sentences in the caller's language, no lists, links or markdown.
   Numero already says the caller is talking to an AI: never pretend to be a person.
5. Use `end_call=true` on your last line, `transfer=true` when the caller asks for a person.
6. `call_ended` needs no reply. Keep looping until the user says stop.
