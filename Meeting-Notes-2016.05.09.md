**Date:** Monday, May 9

**Location:** TU Berlin

**Participants:** Whole team (intermittently)

## Topics

### Report for meetup on Saturday

There was a meetup at the Ethereum office on Saturday. @graup, @HeavyPanda and Jacob attended. Eva from ConsenSys gave a short introduction to [Truffle](https://github.com/ConsenSys/truffle). We asked her some questions about the advantages.

Then @HeavyPanda and @graup started getting into smart contract development and could get some questions answered from the experts. All in all, a quite enjoyable and useful event that we will try to participate in again.

@graup still prefers the already successfully tried setup using Webpack, but will evaluate it a bit more this week and produce a little writeup about the options and decision.

### Encoding chess state and moves

@HeavyPanda looked into possible solutions to store chess state. [0x88](http://web.archive.org/web/20071026130204/http://www.seanet.com/~brucemo/topics/0x88.htm) looks like a good idea so far.

We briefly discussed advantages and disadvantages of storing the whole move history vs. only the current state. For basic validation, the current state seems much easier, but for some special chess rules – e.g. castling, draws –, history (or at least some kind of flags) have to be taken into account. This needs more research, especially in connection with the contract design, as every storage operation will (in the real world) cost money.

### Contract design

The contract shouldn't (or really, can't) do anything "automatic", every action has to be called by a client. So, the clients (UI) should figure out what to ask the contract, e.g. `checkCheckmate()`, `checkDraw()`.

Upon actions, the contract will emit events that clients can listen for (e.g. `GameStarted` or `MoveSucceeded`).

The game, at least in the first incarnation, should follow the idea of decentralisation as close as possible. The game should even be playable (or at least, eventually declare a winner) if all participants and intermediaries fail.

We were talking about contract functions such as `initializeGame`, `joinGame`, `move`...

### Scrum: story/task log

For the most part of the meeting, we collected stories and tasks in our backlog.

**to be completed**