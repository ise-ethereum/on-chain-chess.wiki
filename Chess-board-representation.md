# Requirements

In order to implement a chess game it is important to decide in what structure the board should be saved.
This structure needs to address some requirements
- the state need to save all information to reconstruct the current state of the game
- it should be easy to determine if an move is invalid e.g. move outside of the board
- moving figures based on their move pattern should be easy to do
- the board should be saved memory efficient 

# 0x88 board presentation

The 0x88 board representation is described in : 
http://web.archive.org/web/20070909095550/http://www.seanet.com/~brucemo/topics/0x88.htm

The board is represented in an array holding two 8x8 boards -> 128 fields.

A | B | C | D | E | F | G | H | | | | | | | | | 
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 |
| 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 42 | 43 | 44 | 45 | 46 | 47 |
| 48 | 49 | 50 | 51 | 52 | 53 | 54 | 55 | 56 | 57 | 58 | 59 | 60 | 61 | 62 | 63 |
| 64 | 65 | 66 | 67 | 68 | 69 | 70 | 71 | 72 | 73 | 74 | 75 | 76 | 77 | 78 | 79 |
| 80 | 81 | 82 | 83 | 84 | 85 | 86 | 87 | 88 | 89 | 90 | 91 | 92 | 93 | 94 | 95 |
| 96 | 97 | 98 | 99 | 100 | 101 | 102 | 103 | 104 | 105 | 106 | 107 | 108 | 109 | 110 | 111 |
| 112 | 113 | 114 | 115 | 116 | 117 | 118 | 119 | 120 | 121 | 122 | 123 | 124 | 125 | 126 | 127 |

For representing the board, only the first board is needed. The second board helps for easier computation of the figure movement and positions.

