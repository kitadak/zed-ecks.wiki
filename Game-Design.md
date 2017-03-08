# Puyo Puyo for ZX Spectrum

## Overview

Puyo puyo is a falling block puzzle game similar to tetris.

A pair of colored blobs (known as puyos) fall from the ceiling into
a 6x9 (6x10 with hidden row) size pit.
The top row will be hidden from view.


The pair of blobs can be moved left, right, down, or rotated.

Puyos will continue to fall until they land on the ground or other puyos.

After they land, if 4 or more puyos of the same color are connected, they
will be destroyed.

Destroyed puyos will become empty space, making anything currently above
them cascade down.

Puyos will continue to be cleared as long as they meet the 4+ match requirement.

This can result in a chain of cascading and clears.

## Technical Specifications
Each puyo will only be represented by 4 colors: Red, Blue, Green and Yellow.
A puyo will be composed of a 16x16 sprite. This will take up 2x2 cells on the ZX Spectrum screen.
A puyo will fall in intervals of 1 cell. A puyo can be moved left or right by an interval of 2 cells.

The board will be represented by an array of 60 bytes, with each puyo being 1 byte large.
If the board has settled and there are no more clears, if there exists a puyo at 21, it will result in a game over.
``` 
0 10 20 30 40 50 -- this row is hidden from player view
1 11 21 31 41 51 -- if there is a puyo at 21 when spawning, jump to gameover
2 12 22 32 42 52
3 13 23 33 43 53
4 14 24 34 44 54
5 15 25 35 45 55
6 16 26 36 46 56
7 17 27 37 47 57
8 18 28 38 48 58 
9 19 29 39 49 59
```
``` 
00 0A 14 1E 28 32
01 0B 15 1F 29 33
02 0C 16 20 2A 34
03 0D 17 21 2B 35
04 0E 18 22 2C 36
05 0F 19 23 2D 37
06 10 1A 24 2E 38
07 11 1B 25 2F 39
08 12 1C 26 30 3A 
09 13 1D 27 31 3B
```

```
Cell representation
|7|6|5|4|3|2|1|0|
Bits 7-4 represent the shape of the puyo. This is determined by the orthogonal neighbors of the same color.
7 - Up
6 - Right
5 - Down
4 - Left
Bits 3-2 represent the color of the puyo. 
00 - Blue
01 - Red
10 - Green
11 - Yellow
Bit 1 determines visited/deletion.
0 - unvisited
1 - visited
Bit 0 determines existence.
0 - Empty
1 - Exists
```
```
Current puyo pair representation
Applies for both current and previous position
|7|6|5|4|3|2|1|0|
Bits 7-2 represent position of pivot puyo on board (0-59)
Bits 1-0 representation orientation
00 - up
01 - right
10 - down
11 - left
Starts at position 21 (0x15) in the up orientation, so: 01010100 (0x54)

Pair color
|7|6|5|4|3|2|1|0|
Bits 7-4 are currently unused.
Bits 3-2 represent color of second puyo
Bits 1-0 represent color of pivot puyo
```


## Main gameplay routines to implement

### Easy

| Routine             | Description                                                                          |
|---------------------|--------------------------------------------------------------------------------------|
| Spawn Puyos         | This will generate two randomly colored puyos at a specific memory location.         |
| Detect Game Over    | If a puyo has settled in a certain position at the top of the pit, the player loses. |
| Reset Playing Field | Clears the playing field of all puyos.                                               |
| Settle puyos        | Drops any currently floating puyos to the ground and settles them.                   |


### Medium

| Routine             | Description                                                       |
|---------------------|-------------------------------------------------------------------|
| Controls            | Allows the player to move the puyos and rotate them.              |
| Check rotation      | Checks to see if a puyo can be rotated into the current position. |
| Score calculation   | Calculates score based on puyos cleared and chain count.          |
| Garbage calculation | Determines how much garbage to send to the opponent.              |
| Update screen       | Updates the current position of puyos based on drop speed.        |



### Hard

| Routine         | Description                                                              |
|-----------------|--------------------------------------------------------------------------|
| Clear Puyo      | Detect if 4 or more puyos are connected on the board. If so, clear them. |
| Garbage removal | Cleared puyos will also remove any immediately connected puyos.          |


## Variables 
| Variable        | Size  | Description                                                   |
|-----------------|-------| --------------------------------------------------------------|
| player_board    | 60 B  | The player's board                                            |
| next_puyo       | 2 B   | The next two puyos to be spawned                              |
| player_score    | 4 B   | The player's current score                                    |
| high_score      | 4 B   | The highest score this session                                |
| curr_puyo       | 2 B   | The current puyo pair                                         |