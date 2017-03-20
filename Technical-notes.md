# References #
  * Z80 instruction manual: http://clrhome.org/table/
  * ZX Spectrum 48K ROM disassembly: https://skoolkid.github.io/rom/maps/all.html
  * Z80 tutorial: https://chuntey.wordpress.com/category/z80-assembly/page/3/
  * ZX Spectrum Screen memory map: http://www.animatez.co.uk/computers/zx-spectrum/screen-memory-layout/
  * Binary Coded Decimal: https://www.msx.org/forum/development/msx-development/32-bit-long-ascii
  * 16-bit multiply routine: http://sgate.emt.bme.hu/patai/publications/z80guide/part4.html
# TODO #
  1. Main Loop
  2. Write active puyo to board
  3. Puyo Drop
  4. Greets
  5. Game Over
  6. Score calc/Display
  7. Level 
  8. Avatar
  9. Pause
  10. Sound Effects
  11. Halfway puyo drop
  12. Flickering

# Color attributes #
  * (128xFLASH)+(64xBRIGHT)+(8xPAPER)+INK
  * 0 black, 1 blue, 2 red, 3 magenta, 4 green, 5 cyan, 6 yellow, 7 white.

# Printing #
  * X-Y coordinates:
      - X: 0-21 from top to bottom
      - Y: 0-31 from left to right
  * Print position:
      - If not reset, print pointer moves from left->right, top->bottom

# Audio - Semitones #
  * 046E  DEFB $89,$02,$D0,$12,$86  261.63 Hz - C
  * 0473  DEFB $89,$0A,$97,$60,$75  277.18 Hz - C#
  * 0478  DEFB $89,$12,$D5,$17,$1F  293.66 Hz - D
  * 047D  DEFB $89,$1B,$90,$41,$02  311.13 Hz - D#
  * 0482  DEFB $89,$24,$D0,$53,$CA  329.63 Hz - E
  * 0487  DEFB $89,$2E,$9D,$36,$B1  349.23 Hz - F
  * 048C  DEFB $89,$38,$FF,$49,$3E  369.99 Hz - F#
  * 0491  DEFB $89,$43,$FF,$6A,$73  392.00 Hz - G
  * 0496  DEFB $89,$4F,$A7,$00,$54  415.30 Hz - G#
  * 049B  DEFB $89,$5C,$00,$00,$00  440.00 Hz - A
  * 04A0  DEFB $89,$69,$14,$F6,$24  466.16 Hz - A#
  * 04A5  DEFB $89,$76,$F1,$10,$05  493.88 Hz - B

# Frequently used routines #
  * $0daf - clear screen
  * $1a1b - print number in BC to screen at current position
  * $0b03 - get current print position (stored in BC & HL?)
  * $2d2b - push BC to calculator stack
  * $2da2 - pop calculator stack to BC
  * $2de3 - print top of calculator stack