# Commands

## Roll
Usage: `!roll <input>`  
Aliases: `!r`, `!dice`

Allows the user to roll dice or make simple calculations.

Examples:

* `!r 4+6` returns 10.
* `!r 4d6` returns four `d6`s (4 to 24).
* `!r 2d8+5` returns two `d8`s, plus five (7 to 21).

### Full roll
Usage: `!fullroll <input>`
Aliases: `!fr`

Same as `!roll`, but also shows the results of each individual roll.

### Seeded roll
Usage: `!seededroll <seed> <input>`
Aliases: `!seedroll`, `!sr`

Same as `!roll`, but allows the user to specify a seed. Without it, the seed of a roll is the ID of the message with which the roll was requested.

### Full seeded roll
Usage: `!fullseededroll <seed> <input>`
Aliases: `!fullseedroll`, `!fsr`

Combines the modifications of `!fullroll` and `!seededroll`.

## Help
