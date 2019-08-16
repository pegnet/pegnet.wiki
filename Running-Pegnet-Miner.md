#### Requires
- Synced factomd access
- factom-walletd with funded EC address

# Running the Pegnet Miner

You should have a running factomd and factom-walletd at this point, and have the pegnet binary downloaded. To run the pegnet miner, there is some setup involved with the config file. So let's get that setup.

## Configuration

The default config is located here: https://github.com/pegnet/pegnet/blob/master/defaultconfig.ini
We can use this as a base and copy it to our local directory.

- The first thing we want to change is the `ECAddress`. This is the EC address in our wallet, so you must change the ec address to the one you have funded earlier.
- If you want to earn your mining rewards, we need an FCT address to gather our rewarded PNT. Place that in the `FCTAddress` and `CoinbaseAddress`. If you don't wish to earn the PNT for mining and are just doing it out of the kindness of your heart, I'm sure you can find someone's FCT address to donate your rewards too.
  - If you want to make a new fct address for this, you can do so in your wallet.
- `IdentityChain` is a field you can set to any alphanumeric string (no spaces!) that will help you identify your miner among the rest. This field will mostly like be an identity in the future, but for now set it to something unique for each machine that you have mining. Be advised that this information is published to the blockchain. Avoid using any personally identifiable information or anything else you might want to keep to yourself.
-The `[Oracle]` section will be broken out of this list for a more thorough explanation.

### Configuring the Oracle

Every miner is a price oracle, meaning we have to configure our miner to talk to external sources and place them on-chain. All sources that require an apikey will have a config line with something like `DATASOURCEKEY=CHANGEME`. If you are going to use these sources, you will need to get the API key for those sources. 

This configuration step has it's own page [here](./Configuring-Your-DataSources). There is quite a bit of content, so we moved it to it's own page.

**You must have this properly configured. Don't just skip this step**

### My miner hasn't submitted any records!

There is a config option, `SubmissionCutOff=200`, that will save you money by not submitting oprs if they do not have a chance of winning the rewards. This is configurable, and you can see how it works [here](https://github.com/pegnet/pegnet/blob/develop/utilities/simulate/DifficultyTarget.md). If you want to always submit your oprs, you can set it to `-1` to disable it. It is recommended to keep it on, as it will save you money, and the option defaults to `200`, which is a pretty safe bet. The miner will submit any record it believes it has a chance of getting into the top 200. Setting this too low to 50 can result in fewer rewards, as the hashrate of the network could fluctuate. The miner is making estimations, so it is good to leave margin for error.

## Configuration placement
The pegnet miner will look at `$HOME/.pegnet/defaultconfig.ini` for the config by default.

# Running the pegnet miner
Once you have factomd, factom-walletd, and the config file setup, we can run the miner... just about

There is a few final configuration options you can decide. (these can also be set in the config)
- `--miners` is the number of mining threads to run. To maximize your hash rate, set this to your number of cores
- `--top` is the number of records per block to write to the blockchain. `3` is the default at 3 EC per block or ~432EC per day 

Ok, now we can run the miner

```
pegnet --miners 1 --top 3 --config defaultconfig.ini
```

The miner will begin at the start of the next block (if the block just started, we will have to wait 10mins). The miner will run for the duration of a block, and submit it's records at the end of the block. Once your miner is running, you can sit back, and enjoy the rewards.

If you wish to check up on your performance, you can do so! Explained in [Miner Performance](./Miner-Performance)

## Running multiple miners?

You might want to check out the `netcoordinator` and `netminer`. This is a new feature that enables multiple miners to all be directed at the same coordinator. Meaning only 1 machine needs access to factomd and the internet, and the other miners will solely talk to the coordinator.

The docs for that can be found here: https://github.com/pegnet/pegnet/blob/master/networkMiner/README.md

***

| Previous | Begining | Next |
|:----------:|:----:|:-----:|
|[Acquire Entry Credits](./Acquire-Entry-Credits) | [Mining](./Mining) |  [Miner Performance](./Miner-Performance) |