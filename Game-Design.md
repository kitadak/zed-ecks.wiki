# Puyo Puyo for ZX Spectrum

## Overview

Puyo puyo is a falling block puzzle game similar to tetris.

A pair of colored blobs (known as puyos) fall from the ceiling into
a 6x9 size pit.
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

The board will be represented by an array of 66 bytes, with each puyo being 1 byte large.
If the board has settled and there are no more clears, if there exists a puyo at 23, it will result in a game over.
``` 
 0 11 22 33 44 55 -- this row is hidden from player view
 1 12 23 34 45 56 -- if there is a puyo at 23 when spawning, jump to gameover
 2 13 24 35 46 57
 3 14 25 36 47 58
 4 15 26 37 48 59
 5 16 27 38 49 60
 6 17 28 39 50 61
 7 18 29 40 51 62
 8 19 30 41 52 63
 9 20 31 42 53 64
10 21 32 43 54 65
```

```
|7|6|5|4|3|2|1|0|
Bits 7-4 represent the shape of the puyo. This is determined by the orthogonal neighbors of the same color.
7 - Up
6 - Right
5 - Down
4 - Left
Bits 3-2 represent the color of the puyo. 
00 - Red
01 - Blue
10 - Green
11 - Yellow
Bits 1-0 are used to determine status.
00 - Empty
01 - Exists
10 - Visited
11 - Delete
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


Variables required:
```
| Variable        | Location | Size  | Description                                                   |
|-----------------|----------|-------| --------------------------------------------------------------|
| player_score    | 0x       | 2 B   | The player's current score                                    |
| high_score      | 0x       | 4 B   | The highest score this session                                |
| next_puyo       | 0x       | 2 B   | The next two puyos to be spawned                              |
| player_board    | 0x       | 66 B  | The player's board                                            |
| 



```