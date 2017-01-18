# References #
  * Z80 instruction manual: http://clrhome.org/table/
  * ZX Spectrum 48K ROM disassembly: https://skoolkid.github.io/rom/maps/all.html
  * ZX Spectrum ASCII character set: http://www.worldofspectrum.org/ZXBasicManual/zxmanappa.html
  * Z80 tutorial: https://chuntey.wordpress.com/category/z80-assembly/page/3/
  * ZX Spectrum Screen memory map: http://www.animatez.co.uk/computers/zx-spectrum/screen-memory-layout/

# TODO #
  * Screen fill
  * Dynamic graphics generation
  * Keyboard inputs/movements
  * Collision detection
  * Audio

# Color attributes #
  * (128xFLASH)+(64xBRIGHT)+(8xPAPER)+INK
  * 0 black, 1 blue, 2 red, 3 magenta, 4 green, 5 cyan, 6 yellow, 7 white.

# Printing #
  * X-Y coordinates:
      - X: 0-21 from top to bottom
      - Y: 0-31 from left to right
  * Print position:
      - If not reset, print pointer moves from left->right, top->bottom

# Frequently used routines #
  * $0daf - clear screen
  * $1a1b - print number in BC to screen at current position
  * $0b03 - get current print position (stored in BC & HL?)
  * $2d2b - push BC to calculator stack
  * $2da2 - pop calculator stack to BC
  * $2de3 - print top of calculator stack