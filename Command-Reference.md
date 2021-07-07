# Bot Slash Commands

The following is an except from [doc/usage.md](https://github.com/Ryan-M-Smith/DiscordServerBot/edit/master/doc/usage.md).
It is a list of valid slash commands available with this Discord bot, as well as each command's parameters and a description
of its purpose. Included is a list of Discord command parameter types, which are used in expressing the command parameters.

**Parameter Types** ([source](https://discord.com/developers/docs/interactions/slash-commands#applicationcommandoptiontype>))

| Parameter Type    | Number   |
| ----------------- | :------: |
| SUB_COMMAND       | 1        |
| SUB_COMMAND_GROUP | 2        |
| STRING            | 3        |
| INTEGER           | 4        |
| BOOLEAN           | 5        |
| USER              | 6        |
| CHANNEL           | 7        |
| ROLE              | 8        |
| MENTIONABLE       | 9        |

**Command List**

When reading parameters, make sure you know what the numbers mean (see the chart above)
and know that any parameter name followed by a question mark is **optional**. Most commands
with optional arguments have default parameters for those arguments that will be used if one
is not supplied by the caller. The default values of optional parameters are given with an equal
sign after the parameter type.

**TL;DR:** `<parameter?: 4 = 10>`

* `parameter`: parameter name
* `?`: optional parameter
* `4`: parameter type
* `10`: parameter default value

**Note that you can use** `/help <command>` **to get info about anything here**

| Command    | Parameters        | Description |
| ---------- | ----------------- | ----------- |
| `/8ball`   | `<question: 3>`   | Simulate a magic 8-ball. The question parameter is required, but is only for show and isn't used for anything |
| `/calm`    | None              | Notify the server that a user has entered a calm (zen) state. This command creates and applies the Zen role to the user who invokes it.  |
| `/greet`   | `@<member: 9>`    | Greet a server member. You can use an @-mention, but it isn't required. The username itself is sufficient.     |
| `/info`    | None              | Give info about the server you're on.                                                                          |
| `/ping`    | `<times?: 4 = 1>` | Ping the bot (sends a response with the time it took to receive the command).                                  |
| `/rage`    | None              | Notify the server that a user has entered a rage state.                                                        |
| `/random`  | `<lower?: 4 = -sys.maxsize> <upper?: 4 = sys.maxsize>` | Pick a random number in the range [`lower`, `upper`]                      |
| `/roll`    | `<count?: 4 = 1> <sides?: 4 = 6>` | Roll `count` `sides`-sided dice (default 1 6-sided die)                                        |




