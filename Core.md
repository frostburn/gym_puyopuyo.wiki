# Data layout
The small and wide environments use the bitboard structure defined in *bottom.h*. It uses a 64-bit uint for each of the colors in an 8x8 layout (row-major order, least significant bit in the top left corner).

The tsu and large environments use the bitboard structure defined in *tall.h*. It uses 64-bit uints for each of the colors on the top half of the field and a second set of uints for the bottom half. This makes the gravity routine a little bit faster. Sorry about the mess.

# Module interface
The bitboard data is modified in-place and stored inside python bytearrays. This results in horrible bit manipulations on the python side. Sorry about that too.