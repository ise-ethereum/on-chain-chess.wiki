## Problems to solve

- Moves are normally transmitted via P2P and not to the blockchain
- Player timeout: One player has to be able to prove that they did send a move but the other player didn't answer in time.
- Chess mate: The winner has to independently be able to prove to the contract that they won
- Draw: In case of draw, one player has to independently be able to probe to the contract that the game should end in a draw

## Generally

* All moves are signed: gameId, move no, last game state (signed by last player or from contract), new move
* This way you can always prove that you accepted the last move

## Idea for timeouts

* P1 send their move via P2P to P2
* It is now P2's turn
* P1 never gets a response from P2 (no matter why)
* P1, after response timeout (~10sec), sends `RequestTimeout()` with their signed last move
  * Contract updates game state and sets `timeoutRequested` flag.
  * Creates `TimeoutRequestedEvent` (notifies P2)
* P1, after move timeout (adjustable by game-creator, e.g. 15min), sends `RequestTimeoutWin()`
  * If P2 didn't react in the meantime, P1 has won.
* alternatively, P2 can react now and send their last move to prove that P2 did not timeout