In this article, we are going to present a usable abstraction of games on the Ethereum blockchain.

For this purpose, we consider __two-player, turn-based__ games.

## Contract hierarchy

    Game  >  TurnBasedGame  >  Chess
                                 |
              GameLogic  >  ChessLogic

## Main contract: `TurnBasedGame`

The main contract that players interact with allows to create and join games, keeps track of state and handles winning/losing.

The game itself is abstracted into two parts: __current state__ and __turn__ (or move). A turn is a transaction one player sends to the contract, it is verified against the current state, which is updated if verification is succesful.

The actual verification and state representation is handled by a __game library__ which the main contract calls. That way, the main Game contract can be reused to handle all sorts of games.

All transactions create events if they pass successfully.

```
- initGame()   initialize a game, be player 1
  ->    GameInitialized({gameId: ..., player1Address: ... })
- joinGame()   join an initialized game as player 2
  ->    GameJoined({gameId: ..., player2Address: ... })
- turn()       make a turn in the game, validated by the game logic
  ->    Turn({gameId: ..., turnParams ...})
- claimWin()   claim that the game is won and should end with a winner
  ->    GameEnded({gameId: ..., winner: winnerAddress})
- claimDraw()  claim that the game is drawn and should be ended without a winner
  ->    GameEnded({gameId: ..., winner: 0})
- surrender()  unilateral declaration of losing the game
  ->    GameEnded({gameId: ..., winner: winnerAddress})
- withdraw()   if sender is allowed to (game won/drawn/not started), withdraw the pot's Ether balance that they are entitled to    
- getWinner()
...
```

## Game rules and state: `ChessLogic`

This library will know how to store the game's state and verify state changes (turns).

A game library is where a game's state representation is stored and given meaning to. A player's turn is validated here and possibly rejected.

## Tieing it together

    contract Chess is Game {
        using ChessLogic for ChessLogic.State;
        struct Game {
            address player1;
            address player2;
            string player1Alias;
            string player2Alias;
            address nextPlayer;
            address winner;
            ChessLogic.State state;
       }
       mapping (bytes32 => Game) public games;
       
       function turn(bytes32 gameId, uint[] turnParams) {
           games[gameId].state.move(turnParams);
           super.turn();
       }
       function claimWin(bytes32 gameId, address winningPlayer) {
           games[gameId].state.validateChessmate(winningPlayer);
           super.claimWin();
       }
       ...
    }

## Advantages

- When a turn is invalid, the contract can simply `throw` and thus reset all changes made during this transaction. This can make some games easier to implement as there is no `rollback` necessary.

## Disadvantages

- Heavy computation can quickly become very expensive or even totally unfeasible on the blockchain.