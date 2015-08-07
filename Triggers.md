# What is a trigger?
A trigger is an action the bot will take when it receives a chat message that is not directed to the chatbot (so it's not a reply to the chatbot and does not "mention" the chatbot).

In contrast, a user command is an action taken on a message said _directly to_ the chatbot, either as a reply to one of the chatbot's messages or as a mention.

Only registered users may activate triggers.

# Trigger Listing
Passing an audit (*obsolete in branch [socvr.net-update][beta branch]*):
> passed c++ audit

Emptying a filter:
> There are no items for you to review, matching the filter "off-topic, unclear what you're asking, too broad, primarily opinion-based; [web-applications]"

Running out of close votes:
> You have no more close votes today; come back in 4 hours to continue reviewing.

Hitting the daily review item limit (*obsolete in branch [socvr.net-update][beta branch]*):
> Thank you for reviewing 40 close votes today; come back in 5 hours to continue reviewing.



 [beta branch]: https://github.com/SO-Close-Vote-Reviewers/SOCVR-Chatbot/tree/socvr.net-update 