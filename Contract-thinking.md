This article aims to give some ideas for thoughts about how you can design your contract.

## Logic

- The contract's programming language, Solidity, is turing complete, but you a contract's design can still differ significantly from anything you programmed before.
- The contract does nothing automatically. It only reacts to transactions from the outside.
- Every transaction has a verified sender. You can trust that it came from the account it claims.
- Apart from that, reduce trust wherever you can.
- The contract must ensure that every participant can exercise their rights independently of others.
  - For example in a game, the winner has to be able to prove and claim a win without participation of the loser (who has no incentive to participate anymore).
  - In a bilateral transaction (e.g. between a seller and buyer), the contract can replace an escrow service.

## Security

- [Instead of sending funds, allow withdrawing them](https://blog.ethereum.org/2016/06/10/smart-contract-security/)