The board size is going to be 6x11. The top most row will be hidden, making a visible board size of 6x10.
Board will be represented by 2x8x12 bytes.
The first and last rows/columns will be considered walls.
```
  0  24  48  72  96 120 144 168 
  2  26  50  74  98 122 146 170 <- hidden row, invisible from player view
  4  28  52  76 100 124 148 172 <- 076 determines if player loses or not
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
```

