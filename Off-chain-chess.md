## Problems to solve

- Moves are normally transmitted via P2P and not to the blockchain
- Player timeout: One player has to be able to prove that they did send a move but the other player didn't answer in time.

## Idea

* P1 send their move via P2P to P2
* It is P2's turn
* P1, after move timeout, sends RequestTimeout(myLastMove)
  * Creates TimeoutRequestedEvent (notifies P2)
* P1, after another timeout, sends RequestTimeoutWin()
  * If P2 didn't react in the meantime, P1 has won.
* alternatively, P2 reacts and sends their last move to prove that P2 did not timeout