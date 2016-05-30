For test purposes, we use the ethereum [testnet](https://github.com/ethereum/wiki/wiki/Morden) (Morden).

## Client Usage
Use [Mist](https://github.com/ethereum/mist) with the testnet and visit http://master.ise.filesmania.de or http://develop.ise.filesmania.de

## Server
### Get Started
Install ```geth```, as described here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

Now start ```geth``` for the first time as follows:
```
geth --testnet --fast console
```
> To be able to run ```testrpc``` or the normal Ethereum Wallet without problems, you can use different ports with: ```--port 30301 --rpcport 8101```

You can create a new account in the console with:
```
> personal.newAccount("<password>")
```

To close the ```geth``` client, just use
```
> exit
```

**Important:** The ```--fast``` parameter only works on the first execution with the testnet.
If you close ```geth``` before synchronizing and restart it later on, it will take much longer.  
**But (tipp):** If you delete your local ```chaindata``` folder from the testnet, the ```--fast``` option will work, because you deleted all downloaded blocks.

### Run permanently for Jenkins
We use [nohup](https://wiki.ubuntuusers.de/nohup/) to run `geth` in the background.
```
nohup geth --testnet --unlock 0 --password ~/testnetAccountPasswort --rpc --autodag
```

**Important:** `geth` needs to run on the default port. Otherwise Mist is not able to connect to the blockchain.


## Links
- http://master.ise.filesmania.de (not up yet)
- http://develop.ise.filesmania.de
- [The servers account](http://testnet.etherscan.io/address/0x78ab9626dff0dbd0b4a14eddad8f24d53c801a8a)
- [Add ether to an account in the testnet](http://faucet.ma.cx:3000)

