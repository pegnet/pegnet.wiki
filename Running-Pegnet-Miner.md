#### Requires
- Synced factomd access
- factom-walletd with funded EC address

# Running the Pegnet Miner

You should have a running factomd and factom-walletd a this point, and have the pegnet binary downloaded. To run the pegnet miner, there is some setup involved with the config file. So let's get that setup.

## Configuration

The default config is located here: https://github.com/pegnet/pegnet/blob/master/defaultconfig.ini
We can use this as a base, and copy it to our local directory.

- The first thing we want to change is the `ECAddress`. This is the EC address in our wallet, so you must change the ec address to the one you have funded earlier.
- If you want to earn your mining rewards, we need an FCT address to gather our rewarded PNT. Place that in the `FCTAddress` and `CoinbaseAddress`. If you don't wish to earn the PNT for mining, and are just doing it out of the kindness of your heart, I'm sure you can find someone's FCT address to donate your rewards too.
- `IdentityChain` is a field you can set to any alphanumeric string (no spaces!) that will help you identify your miner among the rest. This field will mostly like be an identity in the future, but for now set it to something unique for each machine that you have mining.
-The `[Oracle]` section will be broken out of this list for a more thorough explanation.

### Configuring the Oracle

Every miner is a price oracle, meaning we have to configure our miner to talk to external sources, and place them on chain. All sources that require an apikey will have a config line with something like `DATASOURCEKEY=CHANGEME`. If you are going to use these sources, 
