`[arg]` means optionnal argument.
With more than one optional argument, the Nth argument must have every arguments informed before itself.
`<arg>` means mandatory argument.

Most of these commands have shortcut, use `!help [command]` to figure it.
The titles are the channels or category where you can use these commands

`<mode>` mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team, it's better to write it at the top.

# Info_chat

### `!info <mode> [mention]`
- mention is a @name if you want the informations on a specific player
- with no mention, the command will be equivalent to `!info <mode> @yourself`

Show every stats of a single player, elo, games played, wins, losses, draws, win/losses ratio, current streaks, best streaks, positions, premium, rank.

### `!leaderboard <mode> [key]`
- key can be any stat you can find in `!info`, it will be how the leaderboards will be ordered
- with no key, the command will be equivalent to `!leaderboard <mode> elo`

Show the leaderboard of the wanted key in the mode you entered.

### `!history <mode> [mention]`
- mention is a @name if you want the informations on a specific player
- with no mention, the command will be equivalent to `!history <mode> @yourself`

Show every matches the player have been in, with the teams, the result and the elo points for that game.

### `!graph <mode> [mention] [key]`
- mention is a @name if you want the informations on a specific player
- with no mention, the command will be equivalent to `!graph <mode> @yourself`
- key must be either `elo` or `wlr`, `elo` by default, if you want to check the `wlr` then the mention must be informed.

Show the graph of the player's evolution through every games he played over the wanted key

### `!overall_stats`
Show the graph of the evolutions of wins of teams (draw, red, blue) since the beginning.

### `!most <mode> [name] [order_key=games] [with_or_vs=with]`

- order_key must € [games, draws, wins, losses], it is the key the table will be ordered by.
- with_or_vs must [with, vs]

Example: !most 4 @Anddy wins with
Show the leaderboard of the people with who I won the most.

### `!info_match <mode> <game_id>`

Show the teams, winners and elo points of that specific game.

### `!ranks <mode>`

Show the name and range of the ranks.

### `!rank <mode> <name>`

Show the name, range and the icon of a specific rank.


