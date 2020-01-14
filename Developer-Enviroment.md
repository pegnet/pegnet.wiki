# How to Setup a Local Development Environment

This short guide will help developers spin up a local pegnet network for testing/development purposes. The guide will assume you already have:

- Git
- Golang
- Binaries `factomd`, `factom-walletd`, `pegnet`, and `pegnetd`
- Repo `github.com/pegnet/pegnet` cloned

## Setup a local factomd network

The first thing you must do is spin up a local factom network. This network will exist only on your local machine. To start factomd in a local network mode: (if you want to reset your local network, just delete `~/.factom/m2/local-database`)

```
# 40 second blocks are quicker to test/work with
factomd -network=LOCAL --blktime=40 --enablenet=false
```

## Configure your pegnet miner

The pegnet miner must be configured before going forward. To do so, we need to copy the pegnet config to the default location. 

```
# If your pegnet repo is not located here, change the path to the cloned pegnet repo
cd $GOPATH/src/github.com/pegnet/pegnet

# Make the directory to store the config file
mkdir ~/.pegnet 
cp config/defaultconfig.ini ~/.pegnet 
```


I would suggest editing ~/.pegnet/defaultconfig.ini and ensuring all the free sources are set to `>0`:
https://github.com/pegnet/pegnet/blob/master/config/defaultconfig.ini#L145-L153. Make sure to not use the same number more than once. `pegnet datasources` will help you figure out to configure the config file. 

**Also** set `SubmissionCutoff` to -1 (found [here](https://github.com/pegnet/pegnet/blob/1e3d3df0bf517f22b130f8a9ab23eafdc94ae047/config/defaultconfig.ini#L86))

(see the [wiki](https://github.com/pegnet/pegnet/wiki/Configuring-Your-DataSources) for for info)

## Setup the pegnet chains

Pegnet requires certain chains to exist on factomd before mining and transactions can start. These chains only need to be created once. There is a helpful script and utility to create these chains, but first we need to start a local wallet for the script to use. 

```
factom-walletd
```

Now we can create the chains
```
# If your pegnet repo is not located here, change the path to the cloned pegnet repo
cd $GOPATH/src/github.com/pegnet/pegnet
./initialization/fundEC.sh
go run initialization/main.go
```

## Run the pegnet miner

Pegnet requires at least 1 miner to be active to exist. So we can start the pegnet miner for your local network:

```
# Only use 1 core, there is no competition
# Ensure to submit enough records (need at least 25 per block)
# --testing because the activation heights need to be ignored
# --log debug shows some more information about the miner's run state
pegnet --miners 1 --top 50 --testing --log debug
```

## Now run pegnetd

```
pegnetd --log trace --testing
```

## Viola

You are now running a local pegnet network. All pegnetd and factom-cli commands will use the local network and wallet. 

# Hard Fork testing

When pegnet undergoes a hardfork, you might want to check your apps against the change. You can see hardfork testing instructions [here](https://github.com/pegnet/pegnet/wiki/Hard-Fork-Testing)