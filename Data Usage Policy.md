TheFoxySurprise ("the bot") collects the following information automatically.

# When rolling dice:
When a `!roll` command is used, the bot takes four numbers from the message: The user ID, the channel ID, the server ID (if the channel is a DM, the channel ID is reused here), and the message ID (not used in `!seededroll`).

The **message ID** is used to determine the random seed of a roll, and is then linked to the response message ID to allow for editing or undoing rolls. This link lasts for five minutes before it's discarded.

The **channel ID** is used to reply to the command within the same channel as it was originally issued in. The ID isn't stored beyond that, except in the case of DM channels (see "server ID").

The **user ID** is used to mention the user when replying to the roll. This doesn't require the bot to read the user's name, because mentions on Discord are transmitted as `<@user's ID>`. For example, `<@296717416749334530>` is how a mention of the bot itself is transmitted.

It's also used in the event that the bot can't reply in the same channel. The bot instead uses the user ID to create a DM channel (if one doesn't already exist) and send the reply there instead.

After that, the user ID is discarded.

The **server ID** is used for saving variables, including automatically saving `{_last}` and `{_ans}`, which are the most recently used roll command and the most recent result, respectively. In the event a roll command is issued in DM, the channel ID is treated as the server ID for this purpose.

# When rolling goes wrong
When an error with the code occurs (excluding errors caused by user input, such as using an operator that doesn't exist or attempting to roll zero dice), an error report is automatically generated, containing:

* The stack trace, which points to the exact part of the code where the error occurred
* The command that was attempted
* 

# When saving a variable
The bot stores three or four things for each saved variable:

* The server in which the variable was saved
* The name of the variable
* The actual value or function of the variable
* If the variable is a function (and in the standard namespace), its most recent result is also saved.

The bot does not store any information on who saved a variable, nor any temporal information at all.

The bot does not make any effort to prevent variables from containing information that identifies anybody. However, it doesn't use such information beyond inserting it in calculations where requested.