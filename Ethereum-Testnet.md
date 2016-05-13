**Work in progress**
***


For test purposes, we create our own private network (blockchain).

## Get Started
Install ```geth```, as described here: https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum

Now start ```geth``` with our network id and a fresh data directory:
```
geth --datadir="<path to empty folder>" --networkid 3432 --ipcdisable console
```
To be able to run ```testrpc``` or the normal Ethereum Wallet without problems, you can use different ports with: ```--port 30301 --rpcport 8101```

You can create a new account in the console with:
```
> personal.newAccount("<password>")
```

Then you want to add our server as peer:
```
admin.addPeer("enode://201496ecb9395a60c5f4a0090c024dff97db31c5c00ac590866f64acf69960d7baac11e4ff09bf9f82fbed37aa000debebb39a11b868b82d6b39203e95e5d6bb@176.9.247.205:30301")
```
> Hint: While the peer on our server is running, your client will automatically reconnect.
> If you are not reconnected, just use the command again.  
> You can also try [this](https://souptacular.gitbooks.io/ethereum-tutorials-and-tips-by-hudson/content/private-chain.html#set-up-static-nodes) (not tested yet).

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
enode://201496ecb9395a60c5f4a0090c024dff97db31c5c00ac590866f64acf69960d7baac11e4ff09bf9f82fbed37aa000debebb39a11b868b82d6b39203e95e5d6bb@176.9.247.205:30301
```

## Sources:
* https://github.com/ethereum/go-ethereum/wiki/Setting-up-private-network-or-local-cluster
