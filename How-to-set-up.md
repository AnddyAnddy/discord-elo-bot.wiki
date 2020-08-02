# Setup
After the bot joined your server, you can use `!init_elo_by_anddy` and it will create everything the bot needs to your server, including channels, roles and permission.

Once your channels are created, you can go to the #init private channel in order to setup modes, ranks, maps and more!
You will find a huge utility for the commands !all_commands and !help whom will save you a lot of time !
***
# Modes
A mode means the N in NvsN, it's how much player can face each other followed either by s or t if it's solo or team mode.

### `!add_mode N`

- N can be any positive integer followed by s or t if it's solo or team mode.


Add the mode NvsN into the available modes and create leaderboards.

### `!delete_mode N`

- N can be any positive integer followed by s or t if it's solo or team mode.


Remove the mode NvsN from the available modes and erase every leadeboards linked to this mode.

### `!modes`
Display the available modes on the server, e.g. the modes you added with `!add_mode`

# Maps
### `!add_map <emoji> <name>`
- Emoji must be a classic emoji available in discord.
- Name is the name of the map, it must be into `" "` for more than one word.
Add the map in the available maps to play


### `!delete_map <name>`
- Name must be the name of an existent map.

Delete the map from the existent maps

### `!maps`
Display the available maps on the server, e.g. the maps you added with `!add_map`

# Ranks

### `!add_rank <mode> <name> <image_url> <from_points> <to_points>`

- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team
- name is the name of the rank. Must be in " " if it is more than one word
- image_url is the link in png, jpg, jpeg to the image of the rank.
- from_points is the points required to have this rank.
- to_points is the max points of this rank.

Add a rank and set this rank to everyone having required points.


# Settings

### `!setfavpos [args...]`

The arguments will now be in the list that players can pick as position.

Example:
`!setfavpos gk dm am st`
Preferably short names 

### `!setpickmode <mode> <pickmode>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team
- new mode:

    0: random teams

    1: balanced teams

    2: random cap, picks 1-1 1-1

    3: best cap, picks 1-1 1-1

    4: random cap, picks 1-2 2-1

    5: best cap, picks 1-2 2-1

Set the way on how the queue acts when the it is full.

### `!setmappick <mode> <pickmode>`
- mode must be a mode in available modes, the N in NvsN with s or t if it's solo/team
pickmode must be an integer corresponding to a mode below
- Maps aren't used
- The map is randomly picked
- The map is picked with emojis

Set the way to pick maps.