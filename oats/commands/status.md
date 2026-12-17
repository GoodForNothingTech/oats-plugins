---
description: Show your Oats conversations that are working or need you
argument-hint: 'optional: a #channel, an @agent or words to search for'
---

Show the person how their work in Oats is going, following the Oats skill. $ARGUMENTS

1. Call `list_conversations` with `column` set to `working`, then again with `column` set to `needs_you`. If the person named a #channel or an @agent above, pass it as `channel`; pass any other words as `query`.
2. For each conversation that needs the person, call `get_conversation` and say in one line what it needs: an approval, an answer to a question, or a reply.
3. Show two short lists, Working and Needs you, with each conversation’s title, channel and Open in Oats link. If both are empty, say nothing is in progress.

Don’t answer approvals or questions from here unless the person asks; then follow the Oats skill and ask before `answer_approval`.
