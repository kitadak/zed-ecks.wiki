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

Check [New Board Representation](https://github.com/addtea/zed-ecks/wiki/New-Board-Representation) for how the board should be accessed.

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
| player_board    | 192 B | The player's board                                            |
| next_puyo       | 2 B   | The next two puyos to be spawned                              |
| player_score    | 4 B   | The player's current score                                    |
| high_score      | 4 B   | The highest score this session                                |
| curr_puyo       | 2 B   | The current puyo pair                                         |