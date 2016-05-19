# make_move()
In make_move a player can make a move from a starting position to a destination.
The parameters are the starting position, the end position and the player color that make the move.
-> make_move(int start_idx,int end_idx,Player color)


1.In order to stay in a consistent state of the board, the methods needs to check if that figure can make the move e.g. the figure is of that players color, the way to the index is free ( Rook) ... usw. This is done by the private method _is_valid(int start_idx, int end_idx,Player color). In case its not a legal move false should me returned, and any changes will be reverted by the _rollback() method.
 
1.1 In case the move is valid,the move should then be made temporarily to further check the the legality of the move in step 2. Temporarily means that the hole board state can be reverted, meaning the method _rollback() will be called. 

2.After this the methods needs to address the issue that even if the move valid, it still can violate the rules. In particular if the moving of the figure causes the king of the moved figures  color to be check. This is checked by the private method _is_legal(int start_idx, int end_idx,Player color). In case this method returns false the board state is reverted by _rollback().

3.This already would make the make_move() figure complete. In order to save computational time, it is also calculated if the opposing party is in check and how often it is in check. This is done by the private method _test_check(int start_idx, int end_idx,Player color).

![pseudo diagram showing the make_move() flow](images/move.png)