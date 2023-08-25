After 126 iterations, I played against it and won twice. The first game I played as Player 1, the second game I played as Player 2 ("-1"). Note that I only won the second game because the bot didn't have a way to avoid moving (there were no places for making a wall); although I didn't think too hard and didn't feel the need to place any walls at all.

Then, I changed the game display to one without board rotations, changed the MCTS settings, and played another game; this time, it **found a bug in the game rules**! on the following board, Player 1 can't win until Player 2 moves their piece:

```
 _ _ _ _ _
| | | | x2|
xxxxxxxxx--
| | | x x1|
------x----
| | | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
```

(This game is the third in the log.)

This is impressive, as the bot has only played 6k games against itself. To master chess, AlphaZero played 44 million games against itself, which is 7000 times more.

*Below is the game log.*

```

Turn  1 Player  1
 _ _ _ _ _
| | |2| | |
-----------
| | | | | |
-----------
| | | | | |
-----------
| | | | | |
-----------
| | |1| | |
-----------
u
 _ _ _ _ _
| | |2| | |
-----------
| | | | | |
-----------
| | | | | |
-----------
| | |1| | |
-----------
| | | | | |
-----------
Turn  2 Player  -1
Turn  3 Player  1
 _ _ _ _ _
| | |2| | |
-----------
| | | | | |
----xxxxx--
| | | | | |
-----------
| | |1| | |
-----------
| | | | | |
-----------
u
 _ _ _ _ _
| | |2| | |
-----------
| | | | | |
----xxxxx--
| | |1| | |
-----------
| | | | | |
-----------
| | | | | |
-----------
Turn  4 Player  -1
Turn  5 Player  1
 _ _ _ _ _
| | |2| | |
-----------
| | | | | |
----xxxxx--
| | |1| | |
--xxxxx----
| | | | | |
-----------
| | | | | |
-----------
l
 _ _ _ _ _
| | |2| | |
-----------
| | | | | |
----xxxxx--
| |1| | | |
--xxxxx----
| | | | | |
-----------
| | | | | |
-----------
Turn  6 Player  -1
Turn  7 Player  1
 _ _ _ _ _
| | x2| | |
----x------
| | x | | |
----xxxxx--
| |1| | | |
--xxxxx----
| | | | | |
-----------
| | | | | |
-----------
h
3 3
 _ _ _ _ _
| | x2| | |
----x------
| | x | | |
----xxxxx--
| |1| | | |
--xxxxxxxxx
| | | | | |
-----------
| | | | | |
-----------
Turn  8 Player  -1
Turn  9 Player  1
 _ _ _ _ _
| | x | | |
----x------
| | x2| | |
----xxxxx--
| |1| | | |
--xxxxxxxxx
| | | | | |
-----------
| | | | | |
-----------
h
4 0
 _ _ _ _ _
| | x | | |
----x------
| | x2| | |
----xxxxx--
| |1| | | |
--xxxxxxxxx
| | | | | |
xxxxx------
| | | | | |
-----------
Turn  10 Player  -1
Turn  11 Player  1
 _ _ _ _ _
| | x | | |
----x------
| | x |2| |
----xxxxx--
| |1| | | |
--xxxxxxxxx
| | | | | |
xxxxx------
| | | | | |
-----------
h
4 2
 _ _ _ _ _
| | x | | |
----x------
| | x |2| |
----xxxxx--
| |1| | | |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
Turn  12 Player  -1
Turn  13 Player  1
 _ _ _ _ _
| | x | | |
----x------
| | x |2| |
xxxxxxxxx--
| |1| | | |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
r
 _ _ _ _ _
| | x | | |
----x------
| | x |2| |
xxxxxxxxx--
| | |1| | |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
Turn  14 Player  -1
Turn  15 Player  1
 _ _ _ _ _
| | x | | |
----x------
| | x | |2|
xxxxxxxxx--
| | |1| | |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
r
 _ _ _ _ _
| | x | | |
----x------
| | x | |2|
xxxxxxxxx--
| | | |1| |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
Turn  16 Player  -1
Turn  17 Player  1
 _ _ _ _ _
| | x | | |
xxxxx------
| | x | |2|
xxxxxxxxx--
| | | |1| |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
v
1 3
 _ _ _ _ _
| | x | x |
xxxxx---x--
| | x | x2|
xxxxxxxxx--
| | | |1| |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
Turn  18 Player  -1
Turn  19 Player  1
 _ _ _ _ _
| | x | x2|
xxxxx---x--
| | x | x |
xxxxxxxxx--
| | | |1| |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
r
 _ _ _ _ _
| | x | x2|
xxxxx---x--
| | x | x |
xxxxxxxxx--
| | | | |1|
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
Turn  20 Player  -1
Turn  21 Player  1
 _ _ _ _ _
| | x | x |
xxxxx---x--
| | x | x2|
xxxxxxxxx--
| | | | |1|
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
u
 _ _ _ _ _
| | x | x1|
xxxxx---x--
| | x | x2|
xxxxxxxxx--
| | | | | |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
Game over: Turn  21 Result  1
 _ _ _ _ _
| | x | x1|
xxxxx---x--
| | x | x2|
xxxxxxxxx--
| | | | | |
--xxxxxxxxx
| | | | | |
xxxxxxxxx--
| | | | | |
-----------
Arena.playGames |################                | (2/2) Eps Time: 221.611s | Total: 0:03:41 | ETA: 0:00:00Turn  1 Player  1
Turn  2 Player  -1
 _ _ _ _ _
| | |1| | |
-----------
| | | | | |
----xxxxx--
| | | | | |
-----------
| | | | | |
-----------
| | |2| | |
-----------
u
 _ _ _ _ _
| | |1| | |
-----------
| | | | | |
----xxxxx--
| | | | | |
-----------
| | |2| | |
-----------
| | | | | |
-----------
Turn  3 Player  1
Turn  4 Player  -1
 _ _ _ _ _
| | | |1| |
-----------
| | | | | |
----xxxxx--
| | | | | |
-----------
| | |2| | |
-----------
| | | | | |
-----------
u
 _ _ _ _ _
| | | |1| |
-----------
| | | | | |
----xxxxx--
| | |2| | |
-----------
| | | | | |
-----------
| | | | | |
-----------
Turn  5 Player  1
Turn  6 Player  -1
 _ _ _ _ _
| | | |1| |
-----------
| | | | | |
----xxxxx--
| | |2| | |
xxxxx------
| | | | | |
-----------
| | | | | |
-----------
v
1 3
 _ _ _ _ _
| | | |1x |
--------x--
| | | | x |
----xxxxx--
| | |2| | |
xxxxx------
| | | | | |
-----------
| | | | | |
-----------
Turn  7 Player  1
Turn  8 Player  -1
 _ _ _ _ _
| | | |1x |
--------x--
| | | | x |
----xxxxx--
| | |2| | |
xxxxx-xxxxx
| | | | | |
-----------
| | | | | |
-----------
v
1 1
Invalid
v
1 0
 _ _ _ _ _
| x | |1x |
--x-----x--
| x | | x |
----xxxxx--
| | |2| | |
xxxxx-xxxxx
| | | | | |
-----------
| | | | | |
-----------
Turn  9 Player  1
Turn  10 Player  -1
 _ _ _ _ _
| x | |1x |
--x-----x--
| x | | x |
----xxxxx--
| | |2| | |
xxxxx-xxxxx
| | x | | |
----x------
| | x | | |
-----------
h
4 2
 _ _ _ _ _
| x | |1x |
--x-----x--
| x | | x |
----xxxxx--
| | |2| | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
Turn  11 Player  1
Turn  12 Player  -1
 _ _ _ _ _
| x | | x |
--x-----x--
| x | |1x |
----xxxxx--
| | |2| | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
l
 _ _ _ _ _
| x | | x |
--x-----x--
| x | |1x |
----xxxxx--
| |2| | | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
Turn  13 Player  1
Turn  14 Player  -1
 _ _ _ _ _
| x | | x |
--xxxxx-x--
| x | |1x |
----xxxxx--
| |2| | | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
l
 _ _ _ _ _
| x | | x |
--xxxxx-x--
| x | |1x |
----xxxxx--
|2| | | | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
Turn  15 Player  1
Turn  16 Player  -1
 _ _ _ _ _
| x | | x |
--xxxxx-x--
| x |1| x |
----xxxxx--
|2| | | | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
u
 _ _ _ _ _
| x | | x |
--xxxxx-x--
|2x |1| x |
----xxxxx--
| | | | | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
Turn  17 Player  1
Turn  18 Player  -1
 _ _ _ _ _
| x | x x |
--xxxxx-x--
|2x |1x x |
----xxxxx--
| | | | | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
u
 _ _ _ _ _
|2x | x x |
--xxxxx-x--
| x |1x x |
----xxxxx--
| | | | | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
Game over: Turn  18 Result  -1
 _ _ _ _ _
|2x | x x |
--xxxxx-x--
| x |1x x |
----xxxxx--
| | | | | |
xxxxx-xxxxx
| | x | | |
----xxxxx--
| | x | | |
-----------
```

```
Turn  1 Player  1
 _ _ _ _ _
| | |2| | |
-----------
| | | | | |
-----------
| | | | | |
-----------
| | | | | |
-----------
| | |1| | |
-----------
u
 _ _ _ _ _
| | |2| | |
-----------
| | | | | |
-----------
| | | | | |
-----------
| | |1| | |
-----------
| | | | | |
-----------
Turn  2 Player  -1
Turn  3 Player  1
 _ _ _ _ _
| | |2| | |
----xxxxx--
| | | | | |
-----------
| | | | | |
-----------
| | |1| | |
-----------
| | | | | |
-----------
u
 _ _ _ _ _
| | |2| | |
----xxxxx--
| | | | | |
-----------
| | |1| | |
-----------
| | | | | |
-----------
| | | | | |
-----------
Turn  4 Player  -1
Turn  5 Player  1
 _ _ _ _ _
| | |2| | |
----xxxxx--
| | | | | |
-----------
| | |1| | |
-----------
| | | | x |
--------x--
| | | | x |
-----------
u
 _ _ _ _ _
| | |2| | |
----xxxxx--
| | |1| | |
-----------
| | | | | |
-----------
| | | | x |
--------x--
| | | | x |
-----------
Turn  6 Player  -1
Turn  7 Player  1
 _ _ _ _ _
| | |2| | |
----xxxxx--
| | |1| | |
-----------
| | | | | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
l
 _ _ _ _ _
| | |2| | |
----xxxxx--
| |1| | | |
-----------
| | | | | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
Turn  8 Player  -1
Turn  9 Player  1
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| |1| | | |
-----------
| | | | | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
r
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| | |1| | |
-----------
| | | | | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
Turn  10 Player  -1
Turn  11 Player  1
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| | |1x | |
------x----
| | | x | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
d
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| | | x | |
------x----
| | |1x | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
Turn  12 Player  -1
Turn  13 Player  1
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| | | x | |
------x----
| | |1x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
d
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| | | x | |
------x----
| | | x | |
-----------
| | |1| x |
xxxxxxxxx--
| | | | x |
-----------
Turn  14 Player  -1
Turn  15 Player  1
 _ _ _ _ _
| | | |2| |
xxxxxxxxx--
| | | x | |
------x----
| | | x | |
-----------
| | |1| x |
xxxxxxxxx--
| | | | x |
-----------
r
 _ _ _ _ _
| | | |2| |
xxxxxxxxx--
| | | x | |
------x----
| | | x | |
-----------
| | | |1x |
xxxxxxxxx--
| | | | x |
-----------
Turn  16 Player  -1
Turn  17 Player  1
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| | | x | |
------x----
| | | x | |
-----------
| | | |1x |
xxxxxxxxx--
| | | | x |
-----------
u
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| | | x | |
------x----
| | | x1| |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
Turn  18 Player  -1
Turn  19 Player  1
 _ _ _ _ _
| | | |2| |
xxxxxxxxx--
| | | x | |
------x----
| | | x1| |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
u
 _ _ _ _ _
| | | |2| |
xxxxxxxxx--
| | | x1| |
------x----
| | | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
Turn  20 Player  -1
Turn  21 Player  1
 _ _ _ _ _
| | | | |2|
xxxxxxxxx--
| | | x1| |
------x----
| | | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
r
 _ _ _ _ _
| | | | |2|
xxxxxxxxx--
| | | x |1|
------x----
| | | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
Turn  22 Player  -1
Turn  23 Player  1
 _ _ _ _ _
| | | | x2|
xxxxxxxxx--
| | | x x1|
------x----
| | | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
ul
invalid action 4
```