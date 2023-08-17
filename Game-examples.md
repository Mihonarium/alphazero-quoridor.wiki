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
Action index  0
Turn  2 Player  -1
 _ _ _ _ _
| | | | | |
-----------
| | |1| | |
-----------
| | | | | |
-----------
| | | | | |
-----------
| | |2| | |
-----------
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
Turn  4 Player  -1
 _ _ _ _ _
| | | | | |
-----------
| | | | | |
-----------
| | |1| | |
-----------
| | | | | |
--xxxxx----
| | |2| | |
-----------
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
Turn  6 Player  -1
 _ _ _ _ _
| x | | | |
--x--------
| x | | | |
-----------
| | | | | |
-----------
| | |1| | |
--xxxxx----
| | |2| | |
-----------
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
Turn  8 Player  -1
 _ _ _ _ _
| x | | | |
--x---xxxxx
| x | | | |
-----------
| | | | | |
-----------
| | | |1| |
--xxxxx----
| | |2| | |
-----------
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
Turn  10 Player  -1
 _ _ _ _ _
| x | | | |
--x---xxxxx
| x | | | |
-----------
| | | | | |
-----------
| | |1| | |
--xxxxxxxxx
| | |2| | |
-----------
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
Turn  12 Player  -1
 _ _ _ _ _
| x | | | |
--x---xxxxx
| x | | | |
-----------
| | x1| | |
----x------
| | x | | |
--xxxxxxxxx
| | |2| | |
-----------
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
Turn  14 Player  -1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x |1| | |
-----------
| | x | | |
----x------
| | x | | |
--xxxxxxxxx
| | |2| | |
-----------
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
Turn  16 Player  -1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x1| | | |
-----------
| | x | | |
----x------
| | x | | |
--xxxxxxxxx
| |2| | | |
-----------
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
Turn  18 Player  -1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | | | |
-----------
| |1x | | |
----x------
| | x | | |
--xxxxxxxxx
| | |2| | |
-----------
Turn  19 Player  1
 _ _ _ _ _
| |2| | | |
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
Action index  0
Turn  20 Player  -1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | | | |
-----------
| | x | | |
----x------
| |1x | | |
--xxxxxxxxx
| | | |2| |
-----------
Turn  21 Player  1
 _ _ _ _ _
| |2| | | |
xxxxxxxxx--
| x | x1| |
--x---x----
| x | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
r
Turn  22 Player  -1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | | | |
-----------
| | x | x |
----x---x--
|1| x | x |
--xxxxxxxxx
| | | |2| |
-----------
Turn  23 Player  1
 _ _ _ _ _
| | |2| | |
xxxxxxxxx--
| x | x |1|
--x---x----
| x | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
u
Game over: Turn  23 Result  1
 _ _ _ _ _
| | |2| |1|
xxxxxxxxx--
| x | x | |
--x---x----
| x | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
Arena.playGames |################                | (2/2) Eps Time: 156.000s | Total: 0:02:35 | ETA: 0:00:00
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
Turn  2 Player  -1
 _ _ _ _ _
| | |1| | |
----xxxxx--
| | | | | |
-----------
| | | | | |
-----------
| | | | | |
-----------
| | |2| | |
-----------
u
Turn  3 Player  1
 _ _ _ _ _
| | | | | |
-----------
| | |2| | |
-----------
| | | | | |
-----------
| | | | | |
--xxxxx----
| | |1| | |
-----------
Turn  4 Player  -1
 _ _ _ _ _
| | |1| | |
----xxxxx--
| | | | | |
-----------
| | | | | |
-----------
| | |2| x |
--------x--
| | | | x |
-----------
u
Turn  5 Player  1
 _ _ _ _ _
| x | | | |
--x--------
| x | | | |
-----------
| | |2| | |
-----------
| | | | | |
--xxxxx----
| | |1| | |
-----------
Turn  6 Player  -1
 _ _ _ _ _
| | |1| | |
----xxxxx--
| | | | | |
-----------
| | |2| | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
u
Turn  7 Player  1
 _ _ _ _ _
| x | | | |
--x---xxxxx
| x | | | |
-----------
| | | | | |
-----------
| | |2| | |
--xxxxx----
| | |1| | |
-----------
Turn  8 Player  -1
 _ _ _ _ _
| | |1| | |
----xxxxx--
| | |2x | |
------x----
| | | x | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
l
Turn  9 Player  1
 _ _ _ _ _
| x | | | |
--x---xxxxx
| x | | | |
-----------
| | x | | |
----x------
| | x |2| |
--xxxxx----
| | |1| | |
-----------
Turn  10 Player  -1
 _ _ _ _ _
| | |1| | |
xxxxxxxxx--
| |2| x | |
------x----
| | | x | |
-----------
| | | | x |
xxxxx---x--
| | | | x |
-----------
d
Turn  11 Player  1
 _ _ _ _ _
| x | | | |
--x---xxxxx
| x | | | |
-----------
| | x |2| |
----x------
| | x | | |
--xxxxxxxxx
| | |1| | |
-----------
Turn  12 Player  -1
 _ _ _ _ _
| | |1| | |
xxxxxxxxx--
| | | x | |
------x----
| |2| x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
r
Turn  13 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | | | |
-----------
| | x2| | |
----x------
| | x | | |
--xxxxxxxxx
| | |1| | |
-----------
Turn  14 Player  -1
 _ _ _ _ _
| | |1| | |
xxxxxxxxx--
| | | x | |
--xxxxx----
| | |2x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
d
Turn  15 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x |2| | |
-----------
| | x | | |
----xxxxx--
| | x | | |
--xxxxxxxxx
| | |1| | |
-----------
Turn  16 Player  -1
 _ _ _ _ _
| | | |1| |
xxxxxxxxx--
| | | x | |
--xxxxx----
| | | x | |
-----------
| | |2| x |
xxxxxxxxx--
| | | | x |
-----------
r
Turn  17 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x2| | | |
-----------
| | x | | |
----xxxxx--
| | x | | |
--xxxxxxxxx
| |1| | | |
-----------
Turn  18 Player  -1
 _ _ _ _ _
| | | | |1|
xxxxxxxxx--
| | | x | |
--xxxxx----
| | | x | |
-----------
| | | |2x |
xxxxxxxxx--
| | | | x |
-----------
u
Turn  19 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | | | |
-----------
| |2x | | |
----xxxxx--
| | x | | |
--xxxxxxxxx
|1| | | | |
-----------
Turn  20 Player  -1
 _ _ _ _ _
| | | | | |
xxxxxxxxx--
| | | x |1|
--xxxxx----
| | | x2| |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
u
Turn  21 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | | | |
-----------
| | x | | |
----xxxxx--
|1|2x | | |
--xxxxxxxxx
| | | | | |
-----------
Turn  22 Player  -1
 _ _ _ _ _
| | | | x |
xxxxxxxxx--
| | | x2x1|
--xxxxx----
| | | x | |
-----------
| | | | x |
xxxxxxxxx--
| | | | x |
-----------
d
Turn  23 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | | | |
-----------
| |2x | | |
----xxxxx--
|1x x | | |
--xxxxxxxxx
| x | | | |
-----------
Turn  24 Player  -1
 _ _ _ _ _
| | | | x |
xxxxxxxxx--
| | | x x1|
--xxxxx----
| | x x2| |
----x------
| | x | x |
xxxxxxxxx--
| | | | x |
-----------
v
2 0
Turn  25 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | x | |
------x----
| |2x x x |
----xxxxx--
|1x x | x |
--xxxxxxxxx
| x | | | |
-----------
Turn  26 Player  -1
 _ _ _ _ _
| | | | x |
xxxxxxxxx--
| x | x x1|
--xxxxx----
| x x x2| |
----xxxxx--
| | x | x |
xxxxxxxxx--
| | | | x |
-----------
h
3 0
Turn  27 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | x | |
--xxxxxxxxx
| |2x x x |
----xxxxx--
|1x x | x |
--xxxxxxxxx
| x | | | |
-----------
Turn  28 Player  -1
 _ _ _ _ _
| | | | x |
xxxxxxxxx--
| x | x x |
--xxxxx----
| x x x2|1|
xxxxxxxxx--
| | x | x |
xxxxxxxxx--
| | | | x |
-----------
ur
Turn  29 Player  1
 _ _ _ _ _
| x | | | |
--xxxxxxxxx
| x | x | |
--xxxxxxxxx
|1| x x x |
----xxxxx--
|2x x | x |
--xxxxxxxxx
| x | | | |
-----------
Turn  30 Player  -1
 _ _ _ _ _
| | | | x |
xxxxxxxxx--
| x | x x2|
--xxxxx----
| x x x | |
xxxxxxxxx--
| | x | x1|
xxxxxxxxx--
| | | | x |
-----------
u
Game over: Turn  30 Result  -1
 _ _ _ _ _
| | | | x2|
xxxxxxxxx--
| x | x x |
--xxxxx----
| x x x | |
xxxxxxxxx--
| | x | x1|
xxxxxxxxx--
| | | | x |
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