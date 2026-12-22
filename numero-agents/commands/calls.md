---
description: Show your recent calls, this month's usage and anything that needs attention
---

Give the user a short report of their Numero calls.

1. `list_calls()` for the recent calls (numbers, times, how each ended; never the words).
2. `usage()` for this month's minutes, spend and limits.
3. `call_stats(days=7)` for answered calls and reply delay.
4. `webhook_deliveries(limit=10)` if the account uses a webhook, to spot failed deliveries.

Keep it to a few lines. Show words of a call only if the user asks for one call and `get_call(call_id)` returns them.
