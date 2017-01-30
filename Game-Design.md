# Puyo Puyo for ZX Spectrum

## Overview

Puyo puyo is a falling block puzzle game similar to tetris.

A pair of colored blobs (known as puyos) fall from the ceiling into
a 6x12 size pit.

The pair of blobs can be moved left, right, down, or rotated.

Puyos will continue to fall until they land on the ground or other puyos.

After they land, if 4 or more puyos of the same color are connected, they
will be destroyed.

Destroyed puyos will become empty space, making anything currently above
them cascade down.

Puyos will continue to be cleared as long as they meet the 4+ match requirement.

This can result in a chain of cascading and clears.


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
| Two player mode | Players should be able to compete against each other by sending garbage. |
| Garbage removal | Cleared puyos will also remove any immediately connected puyos.          |


