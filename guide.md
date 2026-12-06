# Blood on the Clocktower Bot Guide

## Setup

### Option 1 - Manual Setup

Before a manual setup, make sure to clear any previous game state with `/reset`.

For each player, use the `/setup` command to assign their role and position.
- `/setup [player] [role_name] [position]`

If the Drunk/Lunatic/Marionette is in play, make sure to use their **fake** role in `/setup`.


### Option 2 - Script Setup

Use the `/script` command to assign roles and positions randomly from a loaded script.
- `/script [script_name] [optional: forced_roles] [optional: seat_7]`

The players for the game is everyone in the Town Square without the Storyteller role.

`forced_roles` is a comma separated list taking three kinds of entry, in any mix:
- `chef` - put the Chef in the game.
- `-chef` - keep the Chef out of an otherwise random game.
- `drunk=chef` - put the Drunk in the game believing they are the Chef.

e.g. `/script trouble_brewing spy,-chef,drunk=empath`

Using, for example, `marionette=damsel` will both force a Marionette into the game, and exclude a Damsel being selected for real.
Also, using `-dreamer` will stop the Dreamer being used as a fake for a Drunk etc.

**Note:** Do not force more role types than would normally be in a game. e.g. in an 8 player game, you can't force 2 outsiders.
If a role which modifies numbers of roles is chosen, this will be handled automatically. e.g. Baron will add extra outsiders.

`seat_7` is either `True` or `False`. If `True`, an extra player controlled by the Storyteller is added to the game. The Storyteller must 
vote on behalf of Seat 7 in nominations.

## Grimoire
If using the *Script Setup* option, the grimoire will appear automatically in the #storyteller channel.

if using the *Manual Setup* option, use `/grimoire` to send the grimoire to the #storyteller channel once setup is complete.

If a Spy or Widow is in play, you can forward the message containing the grimoire to that player.

The grimoire displays the players in order of seating, along with:
- their alignment (blue circle for good, red square for evil)
- their role and role category (e.g. *Artist* (Townsfolk))
- their death status and ghost vote (Skull for dead, Ghost for remaining ghost vote)
- any current statuses (see below for more details)

`/status [player] [status]` is used to add a status to a player.
`/unstatus [player] [status]` is used to remove a status from a player.
The possible statuses are:
- `poisoned`
- `protected`
- `drunk`
- `mad`
- `lil_monsta` (this is who is holding the Lil' Monsta)

`/realign [player]` is used to swap a player's alignment (Good -> Evil or Evil -> Good).

**Note:** The grimoire will update automatically to show any changes, you don't need to run `/grimoire` again.

## Night
Use `/night` to move players from the Town Square (or any Day voice channel) to private cottages.

Players can not see each other's cottages. Visit each player's cottage that requires it. If you need to simultaneously speak to multiple players in the night phase, drag and drop the players into the same channel.

## Day
Use `/day` to move players to the Town Square from their cottages.

If the demon killed a player, use `/kill [player]` to mark them as Dead. A message in game-chat will tell everyone who died.

You can optionally say how they died with `/kill [player] [reason]`. This is only used for stats.
If you leave it out, the bot works it out from the nominations so far that day: a death announced
before anyone has nominated is recorded as the demon kill, and the player the town has just voted
on is recorded as executed.

At the **start** of the day, use `/vote [minutes]` to set the vote timer. After N minutes has passed, all players will be moved back to the Town Square. Players will get a 10 second warning before moving.

### Nominations
In the nomination phase, if a player nominates, use `/nominate [nominee]` to nominate them.

You can optionally pass who made the nomination with `/nominate [nominee] [nominator]`. This is
only used for stats, so the command works exactly the same if you leave it out.

A list of players appears in seating order, starting with the person next to the nominee. Their death status is displayed along with their ghost vote.

Players can vote or unvote freely until you click `Finalise Vote`. Advise players not to spam the `Vote / Unvote` button as this will likely cause lag for the voting.

To emulate going in a circle to lock in votes, you can say each players name so they stop voting.

**Note:** There is a small delay between a player voting and it appearing in discord. If their vote changes just as you say their name, the vote was likely cast in time.

If a player is executed by the town, use `/kill [player]` to mark them as Dead.
If a player is resurrected by a Professor or other role, use `/resurrect [player]` to mark them as Alive.

When the game is over, use `/winner [team]` (team is Good or Evil) to declare the winner. This will display a message in game-chat. A `Reveal Grimoire` button will appear that you can click to show all players the grimoire.

## Testing the bot

`/test_game [players] [script_name]` builds a game out of stand-in players, so you can see what
the bot actually does without a voice channel full of people.

The options are:
- `players` - how many test players to seat, 3 to 15.
- `script_name` - the script to build from, same as `/script`.
- `forced_roles` - a comma separated list, same as `/script`.
- `simulate` - play the game out before handing it over. *Play a few days* kills a few players,
  hands out statuses and runs nominations, so you can see a mid-game grimoire. *Play to a finish*
  goes further and declares a winner, which banks the game so `/stats` has something to show.
- `include_me` - take one of the seats yourself. Stand-ins cannot click buttons, so this is how you
  test the voting UI, and you get a role DM so you can see how that looks.
- `seed` - rebuild the exact same game again. Handy when a setup looks wrong and you want it back.

Test games are recorded like real ones but flagged, and every `/stats` command hides them unless
you pass `include_test: True`. So testing never pollutes the real numbers.

`/reset` clears the stand-ins, as does starting a real game with `/script`.

## Stats

A game is considered started when either `/script` or `/setup` is run, and finished when `/winner` or `/reset` is run.
The bot will try to figure out the events of a game from the commands. So `/night`, `/day`, `/kill`, and so on. 

The commands are:
- `/stats player [player]` - games, winrate, win streak, most played roles and how they usually die.
- `/stats role [role]` - how often a role is played, how often it wins, and who plays it most.
- `/stats leaderboard [metric] [min_games]` - ranks players or roles. Winrate boards need a minimum number of
  games to qualify (5 by default, change it with `min_games`).
- `/stats game [number]` - a past game, counting back from the most recent. `1` is the latest game.
- `/stats server` - totals across every game: good vs evil, average length, most played roles.

All of them are private by default. Pass `public: True` to post the result in the channel instead.

## Commands for all players
Before the start of a game, ensure that all players understand the commands they can use. 

The commands are:
- `/info [role_name]` - Get information about a role.
- `/positions` - Display the current seating order.
- `/showscript [script_name]` - Display the selected script, a link to the official script tool is provided.
- `/knock [room]` - Knock on a room. The players in that room can choose to them enter or not. **Players should never enter an occupied room without using `/knock`**.
- `/stats [player|role|leaderboard|game|server]` - See the stats for past games.
- `/import_script [script_url]` - Requests the import of a script. An admin must approve it before it is imported. Only urls from the [official script tool](https://script.bloodontheclocktower.com) are allowed.
