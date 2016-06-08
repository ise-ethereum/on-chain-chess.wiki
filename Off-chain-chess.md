## Problems to solve

- Move transmission: normally transmitted via P2P and not to the blockchain
- Player timeout: One player has to be able to prove that they did send a move but the other player didn't answer in time.
- Chess mate: The winner has to independently be able to prove to the contract that they won
- Draw: In case of draw, one player has to independently be able to probe to the contract that the game should end in a draw

## Generally

* All moves are signed: gameId, move no, last game state (signed by last player or from contract), new move
* This way you/your opponent can always prove that the last move was accepted

## Idea for timeouts

* P1 send their move via P2P to P2
* It is now P2's turn
* P1 never gets a response from P2 (no matter why)
* P1, after move timeout, sends `RequestTimeout()` with their signed last move
  * Contract updates game state and sets `timeoutRequested` flag.
  * Creates `TimeoutRequestedEvent` (notifies P2)
* P1, after one more timeout, sends `RequestTimeoutWin()`
  * If P2 didn't react in the meantime, P1 has won.
* alternatively, P2 can react now and send their last move to prove that P2 did not timeout

### faster timeouts
If P1 does not get an ACK from P2 within 10 seconds, P1 sends `RequestTimeout()` to the contract.
If P2 does not react within the timeout period (starting from `TimeoutRequestedEvent`), P1 can trigger `RequestTimeoutWin()`.

## Idea for game with a max time
* P1 send theis `move + current_time_P1` to P2
* P2 calculates `move_time = current_time_P1 + (current_time_P2 - current_time_P1)/2` and sends an ACK with `move_time` to P1
* P1 sends an ACK for `move_time`

### Advantages
* Short fallback time to the contract
* Normal use case very short delay
* Worst use case: short timeout + mine delay  
  this is still acceptable, but in short games, we have to inform the user