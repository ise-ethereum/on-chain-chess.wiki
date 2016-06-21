In this article, we are going to present a usable abstraction of games on the Ethereum blockchain.

For this purpose, we consider __two-player, turn-based__ games.

## Main contract: `Chess is Game`

The main contract that players interact with allows to create and join games, keeps track of state and handles winning/losing.

The game itself is abstracted into two parts: __current state__ and __turn__ (or move). A turn is a transaction one player sends to the contract, it is verified against the current state, which is updated if verification is succesful.

The actual verification and state representation is handled by a __game library__ which the main contract calls. That way, the main Game contract can be reused to handle all sorts of games.

All transactions create events if they pass successfully.

```
- initGame()    ->    GameInitialized({gameId: ..., player1Address: ... })
- joinGame()    ->    GameJoined({gameId: ..., player2Address: ... })
- turn()        ->    Turn({gameId: ..., turnParams ...})
- win()         ->    GameEnded({gameId: ..., winner: winnerAddress})
- surrender()   ->    GameEnded({gameId: ..., winner: winnerAddress})
- draw()        ->    GameEnded({gameId: ..., winner: 0})
- getWinner()
...
```

## Game rules and state: `ChessLogic`

Game rule libraries have to implement the `GameRule` interface.

This library will know how to store the game's state and verify state changes (turns).

A game library is where a game's state representation is stored and given meaning to. A player's turn is validated here and possibly rejected.

## Advantages

- When a turn is invalid, the contract can simply `throw` and thus reset all changes made during this transaction. This can make some games easier to implement as there is no `rollback` necessary.