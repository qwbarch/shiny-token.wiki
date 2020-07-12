Arguments with [] brackets is a value you'd replace with.\n
Example: _/st convert 4_ - Converts the pokemon of the player's 4th party slot\n
Arguments with | means or, so pick one or the other value.\n
Example: _/st login hide_ - Hides login notifications\n
| Command     | Arguments             | Description                     | Permission                 |
|-------------|-----------------------|---------------------------------|----------------------------|
| /st         |                       | Base command                    | shinytoken.command.base    |
| /st check   |                       | Check shiny token count         | shinytoken.command.check   |
| /st convert | [partySlot]           | Convert pokemon to shiny        | shinytoken.command.convert |
| /st login   | show\|hide            | Show/hide login notifications   | shinytoken.command.login   |
| /st add     | [playerName] [amount] | Add token amount to player      | shinytoken.admin.add       |
| /st remove  | [playerName] [amount] | Remove token amount from player | shinytoken.admin.remove    |
| /st reset   | [playerName]          | Reset token amount of player    | shinytoken.admin.reset     |