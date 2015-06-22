# How to use

Commands are given as messages "mentioning" the chatbot.

    @chatbot status

Most commands allow some sort of English flexibility, but don't press your luck.

# Command Listings
Commands are grouped by their permission level. 

## Permission Level: Everyone
These are commands that any person in the chat room can run.

 - **`alive`** - A simple ping command to test if the bot is running.
 - **`commands`** - Shows this list.
 - **`help`** - Prints info about this software.
 - **`running commands`** - Displays a list of all commands that the chat bot is currently running.
 - **`status`** - Tests if the chatbot is alive and shows simple info about it.

## Permission Level: Registered
These are commands only tracked people can run. (to become a tracked user ping one of the room owners)

### Daily flow commands
 - **`current tag`** - Get the tag that has the most amount of manageable close queue items from the SEDE query.
 - **`starting`** - Informs the chatbot that you are starting a new review session (*obsolete in branch [`socvr.net-update`][beta branch]*).
 - **`last session stats`** - Shows stats about your last review session.

### Tags commands
 - **`current tag`** - Get the tag that has the most amount of manageable close queue items from the SEDE query.
 - **`completed tags [min <#>]`** - Shows the latest tags that have been completed by multiple people.
 - **`next <#> tags`** - Displays the first X tags from the SEDE query to focus on.
 - **`refresh tags`** - Forces a refresh of the tags obtained from the SEDE query.
 - **`my completed tags`** - Returns a list of tags you have completed. 

### Session commands
 - **`current session`** - Tells if the user has an open session or not, and when it started.
 - **`end session`** - If a user has an open review session this command will forcefully end that session.
 - **`last session edit count <new count>`** - Edits the number of reviewed items in your last review session.

### Misc. commands
 - **`audit stats`** - Shows stats about your recorded audits.
 - **`start event`** - Shows the current stats from the /review/close/stats page and the next 3 tags to work on.
 - **`stats`** - Shows the stats at the top of the /review/close/stats page.

## Permission Level: Owner
Only people with the highest level of permissions can run these commands. By-design, there is no way the bot can alter a person's permission to be in our out of "owner" status; it must be a manual change in the database.

 - **`(add | track) user <chat id>`** - Adds the user to the registered users list.
 - **`stop bot`** - The bot will leave the chat room and quit the running application.

 [beta branch]: https://github.com/SO-Close-Vote-Reviewers/SOCVR-Chatbot/tree/socvr.net-update