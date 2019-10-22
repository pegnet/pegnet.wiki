# Installation
To setup a miner, we will need the following programs:
- factomd
  - This is the Factom node to interact with the Factom blockchain
- factom-walletd
  - This is a command line based wallet that will store our entry credits and potentially factoids
- factom-cli
  - This is helpful to interact with factomd from the command line
- pegnet
  - The miner. You are here to mine right?

The first 3 can be downloaded from here: https://github.com/FactomProject/distribution#factom-command-line-interface-programs
  - The download link for the EnterpriseWallet is also on this page. We want the command line interface applications farther down the page. The link above should take you right to it.

The pegnet miner can be downloaded from the latest tagged release on this repository. Located here: https://github.com/pegnet/pegnet/releases

Make sure you know where all these binaries are (it is recommended to keep them all together, or place them in your `PATH`). You will need to execute these to setup mining. If you are having issues executing the binaries, it could be lacking execute permission. To fix this, `chmod +x pegnet_os_arch` where `os_arch` is your binary name.

# Running factomd

A running factomd is required to run the miner, and factomd will take some time to sync to mainnet (see https://explorer.factom.com for the current block height). To start syncing, run the `factomd` binary that was downloaded: (assuming you are in the same directory).

```
./factomd
```

http://localhost:8090 will have a control panel to watch your syncing status. You can continue to setup the miner as this syncs.

If you wish to speed up syncing, you can use the bootstrap file located here:https://www.pegged.network/#factom-bootstrap

# Compiling from Source?

All the programs are GoLang, and either have a go.mod or glide.lock file for dependency management. GoLang installation using Go Modules only requires a `go build`. 


***
| Previous | Begining | Next |
|:----------:|:----:|:-----:|
|          |   [Mining](./Mining)   |  [Aquire Entry Credits](./Acquire-Entry-Credits)    |