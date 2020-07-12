| Command     | Arguments             | Description                     | Permission                 |
|-------------|-----------------------|---------------------------------|----------------------------|
| /st         |                       | Base command                    | shinytoken.command.base    |
| /st check   |                       | Check shiny token count         | shinytoken.command.check   |
| /st convert | [partySlot]           | Convert pokemon to shiny        | shinytoken.command.convert |
| /st login   | show\|hide            | Show/hide login notifications   | shinytoken.command.login   |
| /st add     | [playerName] [amount] | Add token amount to player      | shinytoken.admin.add       |
| /st remove  | [playerName] [amount] | Remove token amount from player | shinytoken.admin.remove    |
| /st reset   | [playerName]          | Reset token amount of player    | shinytoken.admin.reset     |\
Arguments with [] brackets is a value you'd replace with.\
Example: **/st convert 4** - Converts the pokemon of the player's 4th party slot\
Arguments with | means or, so pick one or the other value.\
Example: **/st login hide** - Hides login notifications