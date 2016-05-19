# make_move()
In make_move a player can make a move from a starting position to a destination.
The parameters are the starting position, the end position and the player color that make sthe move.
-> make_move(int startidx, endidx)

1.In order to stay in a consistent state of the board, the methods needs to check if that figure can make the move e.g. the figure is of that players color, the way to the index is free ( Rook) ... usw. This is done by the private method _is_valid()

2.After this the methods needs to address the issue that even if valid, it still can violate the rules, in particular if the moving of the figure causes the king of the moved figure to be check. This is done by the private method _is_legal().

3.This already would make the make_move() figure complete. In order to save computational time, it is also calculated if the opposing party is in check and how often it is in check. This is done by the private method _test_check().

![pseudo diagram showing the make_move() flow](ise-ethereum/on-chain-chess/master/images/move.png)