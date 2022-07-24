# Collect mode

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

In fighting mode, the player, with the resources it has collected, faces an opponent controlled by A.I with an already assigned amount of `attribute points`. They are both considered as characters.

Each character starts the match with 100 Health Points. Loosed health cannot be recovered except when the fight is over and the player gets to fight a new opponent.

The player has to choose and make a list of move to be played in an ordered manner against the opponent. The opponent do same against the player. Each move costs `attribute points` when used.

The list of moves can be empty or with a length different from the opponent. In this case, the gap of the move list is filled with the "Guard" move (see definition below).

When every character has done its move list, the lists are played, each move is performed in sequence individually and consumes required points until there's no move left.

## Attributes
* **Attack** - `Damage multiplier and defense penetration.` _Trumps over defense_.
* **Defense** - `Protection against attacks.` _Trumps over speed_.
* **Speed** - `The character with the greater speed does it moves the first, if equal opponent has priority, is repeated for each move.` _Trumps over attack_.

## Meta-moves
* **Attack move** - If both characters perform an attack move, the one with the higher speed or having priority attacks and consumes its move first. An attacking character is not considered as defending itself and so has 0 defense.
* **Defend move** - The character is passive, if he's attacked, he receives a reduced health loss, this amount of reduction is defined by the performed moves.
* **Instant move** - This move is directly used by the character without entering the move list.

## Moves
* **Guard** - Consumes no `attributes points`, the character attacks (with only 50% of its attack) if its speed is superior, else he defends himself (with only 50% of its defense).

### Pure moves
* **Red Strike** - Costs 10 red AT - The character attacks with 150% of its attack and reduce opponent's defense by 5 until the end of the move.
* **Blue Shield** - Costs 10 blue AT - The character defends himself with 150% of its defense, this move is triggered even if the opponent has a greater Speed.
* **Green Warm-up** - Costs 10 green AT - Increases speed by 25 for the remaining of the fight, the character defends himself with 75% of its defense.

### Hybrid moves
<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Cost</th>
<th>Effect</th>
</tr>
<tr>
<td>Magenta Shock</td>
<td>Attack move</td>
<td>10 red and 10 blue AT</td>
<td>WIP, removes next opponent move.</td>
</tr>
<tr>
<td>Yellow Lightning</td>
<td>Attack move</td>
<td>10 red and 10 green AT</td>
<td>WIP.</td>
</tr>
<tr>
<td>Cyan Dodge</td>
<td>Defend move</td>
<td>10 blue and 10 green AT</td>
<td>If defense and speed are both higher than opponent ones, opponent's attack is cancelled, else the user defends himself with 100% of its defense.</td>
</tr>
</table>

### Cycling - Converts a color to another one
<table>
<tr>
<th>Name</th>
<th>Type</th>
<th>Cost</th>
<th>Effect</th>
</tr>
<tr>
<td>Red Cycling</td>
<td>Instant move</td>
<td>20 red AT</td>
<td>Converts to 10 blue AT.</td>
</tr>
<tr>
<td>Blue Cycling</td>
<td>Instant move</td>
<td>20 blue AT</td>
<td>Converts to 10 green AT.</td>
</tr>
<tr>
<td>Green Cycling</td>
<td>Instant move</td>
<td>20 green AT</td>
<td>Converts to 10 red AT.</td>
</tr>
</table>



***
Once all the moves are played, the player goes to the Collecting mode to try to get more points.
***
# Simulation
Player :
* HP : 100
* ATK : 20
* DEF : 20
* SPD : 20

Opponent :
* HP : 100
* ATK : 20
* DEF : 20
* SPD : 20

Red Strike Vs Pure stats :
* ATK * 1.5 = 30 VS Opponent.DEF - 5 = 15
* 30 - 15 = 15
* 100 HP -> 85 HP

Red Strike Vs Guard :
* ATK = 30 VS (Opponent.DEF * 0.5) - 5 = 10 - 5 = 5
* 30 - 5 = 25
* 100 HP -> 75 HP

Red Strike Vs Blue Shield :
* ATK = 30 VS (Opponent.DEF * 150) - 5 = 30 - 5 = 25
* 30 - 25 = 5
* 100 HP -> 95 HP

Red Strike Vs Green Warm-up :
* ATK = 30 VS (Opponent.DEF * 0.75) - 5 = 15 - 5 = 10
* 30 - 10 = 20
* 100 HP -> 80 HP

Guard Vs Guard :
* ATK * 0.5 = 10 VS Opponent.DEF * 0.5 = 10
* 10 - 10 = 0
* 100 HP -> 100 HP

Mathematical Function
* Red Strike (C1.ATK, C2.DEF, C2.DEFMALUS) => (C1.ATK * 1.5) - ([C2.DEF * C2.DEFMALUS] - 5)