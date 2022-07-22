# Harvesting mode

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

In fighting mode, the player, with the resources it has harvested, faces an opponent controlled by A.I with an already assigned amount of `attribute points`. They are both considered as characters.

Each character starts the match with 100 Health Points. Loosed health cannot be recovered except when the fight is over and the player gets to fight a new opponent.

The player has to choose and make a list of move to be played in an ordered manner against the opponent. The opponent do same against the player. Each move costs `attribute points` when used.

The list of moves can be empty or with a length different from the opponent. In this case, the gap of the move list is filled with the "Guard" move (see definition below).

When every character has done its move list, the lists are played, each move is performed in sequence individually and consumes required points until there's no move left.

## Attributes
* **Attack** - `Damage multiplier and defense penetration.` _Trumps over defense_.
* **Defense** - `Protection against attacks.` _Trumps over speed_.
* **Speed** - `The character with the greater speed does it moves the first, if equal opponent has priority, is repeated for each move.` _Trumps over attack_.

## Moves
* **Guard** - Consumes no `attributes points`, the character attacks (with only 50% of its attack) if its speed is superior, else he defends himself (with only 50% of its defense).

TODO - 3 pure moves, 3 hybrids :
* **Red Strike** - Costs 10 red AT - The character attacks with 150% of its attack and reduce opponent's defense by 5 until the end of the move.
* **Blue Shield** - Costs 10 blue AT - The character defends himself with 150% of its defense, this move is triggered even if the opponent has a greater speed.
* **Green Warm-up** - Costs 10 green AT - Increases speed by 20 for the remaining of the fight, the character defends himself with 75% of its defense.
* Magenta
* Yellow
* **Cyan Dodge** - Costs 10 blue and 10 green AT - If defense and speed are both higher than opponent one, the character don't take damage, else he defends himself with 100% of its defense, this move is triggered even if the opponent has a greater speed.

***
Once all the moves are played, the player goes to the harvesting mode to try to get more points.
***