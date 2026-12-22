---
description: Send one text message to a phone number, after you confirm it
argument-hint: "<+number> <what to say>"
---

Send one text message: $ARGUMENTS

1. Run `list_messages(limit=1)` to see which channels are on. If none is, tell the user and stop.
2. Repeat to the user the number, the channel and the exact text, say that a message costs credit, and ask for an
   explicit yes. Do not send without that yes in this conversation; if they change anything, repeat it and ask again.
3. `send_message(to, text, channel)`, once. If it fails or the answer is unclear, check `list_messages` before anything
   else: never send it a second time on your own.
4. Tell the user what happened.

Message only people who expect to hear from the user. Never send to a list of numbers.
