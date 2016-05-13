**Still in development**
***

# Ethereum Testnet

For test purposes, we create our own private network (blockchain).


## Get Started
Install ```geth```, as described here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

```
geth --datadir="<path to empty folder>" --networkid 3432 console
```
You can use different ports with: ```--port 30301 --rpcport 8101```

a ```--ipcdisable```

You can create an account in the console with
```
> personal.newAccount("<password>")
```

Then you want to add our server as peer:
```
admin.addPeer("enode://2f7cd7abc4aa7229788a595ece34af1aeff9742274d07f0e960d73e3b4e43f0a5d7b550e88617352ed62539ebf1a80780c0ba296bb4ca2a669885e74aff8d463@176.9.247.205:30301")
```

You can test the connection by typing in geth console:
```
> net.listening
true
> net.peerCount 
1
> admin.peers
...
```

## Peer
```
enode://2f7cd7abc4aa7229788a595ece34af1aeff9742274d07f0e960d73e3b4e43f0a5d7b550e88617352ed62539ebf1a80780c0ba296bb4ca2a669885e74aff8d463@176.9.247.205:30301
```

## Sources:
* https://github.com/ethereum/go-ethereum/wiki/Setting-up-private-network-or-local-cluster
