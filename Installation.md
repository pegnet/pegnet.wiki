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

The first 3 can be downloaded from here: https://github.com/FactomProject/distribution

The pegnet miner can be downloaded from the latest tagged release on this repository.

Make sure you know where all these binaries are (it is recommended to keep them all together, or place them in your `PATH`). You will need to execute these to setup mining.

# Compiling from Source?

All the programs are GoLang, and either have a go.mod or glide.lock file for dependency management. GoLang installation using Go Modules only requires a `go build`. 