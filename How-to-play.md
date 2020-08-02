`[arg]` means optionnal argument.

`<arg>` means mandatory argument.

Most of these commands have shortcut, use `!help [command]` to figure it.
The titles are the channels or category where you can use these commands

# Register

### `!register <mode>`
- mode must be a mode in available modes, the N in NvsN followed by s if you're playing solo elo or t if you're playing team elo
Example: `!r 4s` will register me to solo 4vs4

Register yourself to the wanted mode. You can not join a game if you didn't register.

### `!register_all`

Register yourself to every available mode, don't use this command if you don't want to play in every mode.

### `!rename [new_name]`
- Without argument, this will rename you in the leaderboards with your current discord nickname on the server
- With argument, this will rename you in the leaderboards with the argument, write between `" "` for more than one word

Rename the user in the leaderboards.

### `!pos [...positions]`
- Put the order of your positions from your prefered to the least prefered.

Example: `!pos 4s dm st gk am`
Tell the bot that my prefered position for 4vs4 solo is dm, then st, then gk...
dm, st, gk, am are the positions set by the moderators, they doesn't exist on initialization.
And it will be shown on the queue.

***
# Solo elo

### `!join`
Join the current queue.

### `!leave`
Leave the current queue.

### `!pick <mention_or_position_in_queue>`

Pick a player in the remaining player.
Use position_in_queue preferably

Let's say Anddy is the red captain, and it's his turn to pick.
Remaining players:
1) @orp
2) @grünersamt

To pick orp, Anddy can either do: `!p @orp` or `!p 1`

The bot will tell you how many players you have to pick, if it's two, you can use `!p 1 2`, `!p @orp 2` etc.

### `!queue`
Show the current queue.


### Click on emojis if the map pick mode is set to "The map is picked with emojis".

# Teams elo
### `![join_with|jw] [mentions...]`

Join the queue with your own team.

Example in 4vs4:
`!jw @player1 @player2 @player3`

### `![leave_with|lw]`
Leave the queue with your own team.

### `!queue`
Show the current queue.

***
# Submit
All these commands needs `manage_roles` permission

### `!submit <mode> <game_id> <winner>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team
- game_id must be the id of the game, written in the queue or in game announcements
- winner is 0 if it's a draw, 1 if the team 1 (Red) won or 2 if the team 2 (Blue) won
Example: `!s 4s 10 1` will set the winner to red for the game n°10 in 4vs4 solo

Submit the result of a game, update the rankings.

### `!undo <mode> <game_id>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team
- game_id must be the id of the game, written in the queue or in game announcements

As opposite to submit, this will undo the game and set the rankings as if the game was never submitted.

### `!cancel <mode> <game_id>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team
- game_id must be the id of the game, written in the queue or in game announcements

Cancel the game if it couldn't be played.

### `!uncancel <mode> <game_id>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team
- game_id must be the id of the game, written in the queue or in game announcements

Uncancel the game if it was wrongly canceled.

### `!undecided <mode>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team

Show the game that have not been submitted yet.

### '!canceled <mode>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team

Show every games that have been canceled.

### `!archived <mode>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team

Show every games that have been ever played.


# Autosubmit

### `!autosubmit <mode> <game_id> <winner>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team
- game_id must be the id of the game, written in the queue or in game announcements
- winner is 0 if it's a draw, 1 if the team 1 (Red) won or 2 if the team 2 (Blue) won

Exactly the same as `!submit` but it allows every player that played in the match to submit.
After the auto submit, the bot will mention everyone, and they will have to put a reaction whether they agree
When (nb_players_per_team + 1) put a positive reaction, the game is saved in rankings
When (nb_players per team) put a negative reaction, the game is not added and the submit has to be done again.
If a moderator submits the game meanwhile, this auto submit becomes useless.


