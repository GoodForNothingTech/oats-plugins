---
description: Show what’s waiting on you in Oats
argument-hint: 'optional: what to look for'
---

Show the person what waits on them in Oats, following the Oats skill. $ARGUMENTS

1. Call `list_inbox`.
2. Show what it returns, most urgent first, each with its Open in Oats link:
   - approvals: which agent asks, what it wants to do and the risk label;
   - questions agents asked the person, with their options;
   - tasks paused by the spend limit;
   - unread mentions.
3. If nothing waits, say so in one line.

Don’t answer any approval or question yet. If the person then asks you to, show that item again, wait for their clear answer, and only then call `answer_approval` or `reply_to_conversation`.
