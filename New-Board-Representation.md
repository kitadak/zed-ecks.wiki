The board size is going to be 6x11. The top most row will be hidden, making a visible board size of 6x10.
Board will be represented by 2x8x12 bytes.
The first and last rows/columns will be considered walls.
```
000 024 048 072 096 120 144 168 
002 026 050 074 098 122 146 170 <- hidden row, invisible from player view
004 028 052 076 100 124 148 172 <- 076 determines if player loses or not
006 030 054 078 102 126 150 174
008 032 056 080 104 128 152 176
010 034 058 082 106 130 154 178
012 036 060 084 108 132 156 180
014 038 062 086 110 134 158 182
016 040 064 088 112 136 160 184
018 042 066 090 114 138 162 186
020 044 068 092 116 140 164 188
022 046 070 094 118 142 166 190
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

Bit |03| -> existence
0 = empty, 1 = filled

Bits |02|01|00| -> represent color
GRB
Puyos come in Blue, Red, Green, and Yellow.
001 -> Blue
010 -> Red
100 -> Green
110 -> Yellow

These bits match where the attribute bytes store INK color.
```

