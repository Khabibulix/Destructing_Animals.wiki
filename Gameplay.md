# Plateform mode

Horizontal left-to-right scroller, the player is forced to move forward and can only perform height adjustable jumps.

The level is procedurally generated with the help of pre-made tilemaps combined together randomly.

The player has 1 minute to collect tokens found in the map to increase its attributes and power :
* **Red** - _Attack_ - `Jump height`
* **Blue** - _Defense_ - `Map dezooming`
* **Green** - _Speed_ - `Scroll speed`
* **White** - `Increases all stats`
* **Black** - `Reduces all stats`

All stats are capped to 100 `attribute points` maximum for each kind.

***
Once the timer has ended, the player goes to the fighting mode to use its points.
***
# Fighting mode

In fighting mode, the player, with the resources it has harvested, faces an opponent controlled by A.I with an already assigned amount of `attribute points`. They are considered as character.

Each character starts with 100 Health Points. Loosed health cannot be recovered except when the fight is over and the player get to fight a new opponent.

The player has to choose and make a list of move to be played in an ordered manner against the opponent. The opponent do same against the player. Each move costs `attribute points` when used.

The list of moves can be empty or with a length different from the opponent. In this case, the gap of the move list is filled with the "Guard" move (see definition below).

When every character has its move list, the lists are played, each move is performed in sequence individually and consumes required points until there's no move left.

## Attributes
* Attack - Damage multiplier and defense penetration. Trumps over defense.
* Defense - Protection against attacks. Trumps over speed.
* Speed - The character with the greater speed attacks the first, if equal opponent has priority. Trumps over attack.

## Moves
* Guard - Consumes no `attributes points`, the character attacks if its speed is superior, else he defends.

***
Once all the moves are played, the player goes to the plateform mode to harvest more points.
***