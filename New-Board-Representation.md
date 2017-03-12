The board size is going to be 6x11. The top most row will be hidden, making a visible board size of 6x10.
Board will be represented by 2x8x12 bytes.
The first and last rows/columns will be considered walls.
Index representation: (Get index and shift left to get the puyo at that board location)
```
6x10 visible board, with first and last columns and bottom row as walls

  0  12  24  36  58  60  72  84 <- hidden row, invisible from player view
  1  13  25  37  59  61  73  85 <- 37 determines if player loses or not
  2  14  26  38  50  62  74  86
  3  15  27  39  51  63  75  87
  4  16  28  40  52  64  76  88
  5  17  29  41  53  65  77  89
  6  18  30  42  54  66  78  90
  7  19  31  43  55  67  79  91
  8  20  32  44  56  68  80  92
  9  21  33  45  57  69  81  93
 10  22  34  46  58  70  82  94
 11  23  35  47  59  71  83  95
```
Byte representation: 
```
  0  24  48  72  96 120 144 168 <- hidden row, invisible from player view
  2  26  50  74  98 122 146 170 <- 74 determines if player loses or not
  4  28  52  76 100 124 148 172 
  6  30  54  78 102 126 150 174
  8  32  56  80 104 128 152 176
 10  34  58  82 106 130 154 178
 12  36  60  84 108 132 156 180
 14  38  62  86 110 134 158 182
 16  40  64  88 112 136 160 184
 18  42  66  90 114 138 162 186
 20  44  68  92 116 140 164 188
 22  46  70  94 118 142 166 190
```

A puyo will be represented as follows:

```
|07|06|05|04|03|02|01|00| <- even byte
|15|14|13|12|11|10|09|08| <- odd byte

Bits |07|06|05|04| -> orthogonally-connected puyos.
0 = Not Connected, 1 = Connected
07 -> up
06 -> right
05 -> down
04 -> left

Bit |03| -> visited bit, used for clearing algorithm
0 -> unvisited, 1 -> visited

Bits |02|01|00| -> represent color
GRB
Puyos come in Blue, Red, Green, and Yellow.
001 -> Blue
010 -> Red
100 -> Green
110 -> Yellow

These bits match where the attribute bytes store INK color.

Special colors: 
000 -> Empty Space
111 -> Wall

Note: Empty space is assumed to be 0x00 (i.e. visited bit is also 0)
```

## Current active puyo pair information ##
```
prev_pair (2 bytes): Previous position of active pair
curr_pair (2 bytes): Updated position of active pair

|07|06|05|04|03|02|01|00| <- first byte
|15|14|13|12|11|10|09|08| <- second byte

For both the variables above:
Bits 07-00 represent pivot puyo position on board (0-95)
Bits 09-08 represent the pair orientation
00 - up
01 - right
10 - down
11 - left
Bits 15-10 are unused and should be 0's unless otherwise stated

pair_color (1 byte): Active puyo pair color
|7|6|5|4|3|2|1|0|
Bits 7-6 are unused and should be 0's unless otherwise stated
Bits 5-3 determines color of pivot puyo
Bits 2-0 determines color of second puyo
001 -> Blue
010 -> Red
100 -> Green
110 -> Yellow
```

## Comments ##
* With the above representation, visible board is 6x9 (9 visible rows + 2 top/bottom walls + 1 hidden = 12)
* Can afford 6x10 visible rows now that rotation routine needs 2 bytes for orientation anyway