---
description: Place a phone call with a purpose and report the outcome (once calls out are on for the account)
argument-hint: "<+number> <what the call is for>"
---

Place one phone call: $ARGUMENTS

1. Run `list_numbers` and read whether the account may call out. If it may not, tell the user that calls out are
   not on for this account yet (Numero turns them on) and stop. Do not try another way.
2. Repeat to the user the number you will call and the purpose you will send, word for word, and ask for an
   explicit yes. Do not call without that yes in this conversation; if they change anything, repeat it and ask again.
3. `place_call(to, purpose, outcome=true)`. The purpose holds everything needed when they answer: who they are,
   what to say, what to find out.
4. Keep `wait_for_caller(timeout_s=50)` running and answer with `reply(call_id, text)` like an incoming call, then
   `get_call(call_id)` for the outcome and tell the user what happened.
