## What is PegNet mining?

The PegNet is a decentralized currency exchange. Prices are reported by the PegNet mining community and, with their help, users are able to buy and sell currencies peer-to-peer. PegNet runs on the Factom blockchain. As such, it relies on factom Entry Credits in order to perform the mining action. It also requires access to APIs that will allow you to request real-time exchange rate data.

For more information, you can check out the PegNet [FAQ](https://github.com/pegnet/pegnet/wiki/FAQ).

If you have any questions or want to stay up to date on the latest PegNet discussions, join the [Discord server](https://discord.gg/V6T7mCW).

## How does Mining Work?

The mining process itself is simple and doesn't take place in the usual method. In this case, you'll be publishing a set of Factom Chains with a very specific payload of data. Each chain will represent the prices of the PegNet assets as you found them using your chosen discovery method. After each block is published, all of the entries within it will be analyzed by the miners and the reward will go to the miners that have given the most authoritative answers.

This authority comes from two sources. First, the answer must have sufficient cryptographic hashing power to be within the top fifty responses. This is done by hashing the data in order to get the highest hash. The hashing algorithm employed by PegNet is designed to be RAM access bound. CPU or GPU hardware has less of an impact on the overall performance of the hashing challenge.

Once the top fifty answers have been determined, a second selection process takes place. A sorting algorithm is employed that tries to locate the set of prices that is closest to the overall median price. Outliers are removed from the set in succession until only ten answers remain. These ten will become the recipients of the block reward.

## The OPR

Each entry that is published as part of the mining process must contain the Oracle Price Record. This allows the miners to give the PegNet network real-time price information. The OPR includes the full list of the PegNet assets as well as their current price in PNT. The full list of these currencies will be placed into an asset entry that is added to the oracle chain.

## Mining Awards

The PegNet provides a static 5000 PNT reward with every block. This award will go to the top ten miners that survive the winnowing process described earlier. Within this group, the majority of the 5000 PNT will go to the answers that are found to be closest to the median prices.

1st - 800 PNT
2nd - 600 PNT
3-10 - 450 PNT

## Quick Start Guide

To begin mining on PegNet you’ll need to have a full node running on both PegNet and the Factom network. This guide will show you how.

### Setup Factomd

1. Download the Installer. You can find the correct install for your system on the Factom Project [GitHub repository](https://github.com/FactomProject/distribution#factom-command-line-interface-programs).

2. Start factomd using the CLI command, factomd

3. You can verify that it's running by accessing http://localhost:8090/ in your browser.

4. Start Factom Walletd with the command, factom-walletd. You may have to open a separate terminal window for this.

### Setup Pegnet Node

1. Clone the [PegNet repository](https://github.com/pegnet/pegnet).

2. Setup config file. You can get a headstart by downloading the default file from the [PegNet repo](https://github.com/pegnet/pegnet/blob/master/defaultconfig.ini). It will look something like this:

```ini
[Debug] # Randomize adds a random factor +/- the give percent. 3.1 for 3.1%
Randomize=0.0 # Turns on logging so the user can see the OPRs and mining balances as they update
Logging=true # Puts the logs in a file. If not specified, logs are written to stdout
LogFile=

[Miner] # Options to setup a networked miner to a coordinator
MiningCoordinatorPort=:7777
MiningCoordinatorHost=localhost:7777

    NetworkType=LOCAL
    NumberOfMiners=1


    # The number of records to submit per block. The top N records are chosen, where N is the config value
    RecordsPerBlock=3
    Protocol=PegNet
    Network=TestNet

    # For LOCAL network testing, EC private key is
    # Es2XT3jSxi1xqrDvS5JERM3W3jh1awRHuyoahn3hbQLyfEi1jvbq EC3TsJHUs8bzbbVnratBafub6toRYdgzgbR7kWwCW4tqbmyySRmg
    ECAddress=EC3TsJHUs8bzbbVnratBafub6toRYdgzgbR7kWwCW4tqbmyySRmg

    # For LOCAL network testing, FCT private key is
    # Fs3E9gV6DXsYzf7Fqx1fVBQPQXV695eP3k5XbmHEZVRLkMdD9qCK
    FCTAddress=FA2jK2HcLnRdS94dEcU27rF3meoJfpUcZPSinpb7AwQvPRY6RL1Q
    CoinbaseAddress=FA2jK2HcLnRdS94dEcU27rF3meoJfpUcZPSinpb7AwQvPRY6RL1Q
    IdentityChain=prototype

[Oracle] # Must get a key from here https://apilayer.com/
APILayerKey=CHANGEME # Must get an api key here https://openexchangerates.org/
OpenExchangeRatesKey=CHANGEME

    # Choose where the get the different asset pricing from by putting a `1`.
    # Currencies

    APILayer=1
    ExchangeRatesAPI=0
    OpenExchangeRates=0

    # Crypto
    CoinCap=1

    # Commodities
    Kitco=1
```

3. Choose a unique identifier. This will be a publicly viewable identifier that represents your machine. Be advised that this information is published to the blockchain. Avoid using any personally identifiable information or anything else you might want to keep to yourself. You can set the identifier using the [IdentityChain value](https://github.com/pegnet/pegnet/blob/master/defaultconfig.ini#L72) in the settings file.

4. Create a factoid (FCT) address. You’ll need this to claim rewards. If you have one, you can skip ahead to the next step. If not, create a new address using the newfctaddress command on the [Factomd CLI](https://docs.factom.com/cli#generate-a-factoid-address).

```
factom-cli newfctaddress
```

5. Set your FCT address in the [config file](https://github.com/pegnet/pegnet/blob/master/defaultconfig.ini#L70).

6. Create an entry credit (EC) address. This will be required for the mining process. This is done by calling the newecaddress command on [the CLI](https://docs.factom.com/cli#generate-an-entry-credit-address).

```
factom-cli newecaddress
```

7. Set your EC address in the [config file](https://github.com/pegnet/pegnet/blob/master/defaultconfig.ini#L66).

8. Fund your EC address. Mining on PegNet will require 3 ECs per block or roughly 432 ECs per day. You can fund your EC address by converting FCT to EC or by purchasing EC directly at the [Entry Credit Store](https://factom.world/factom-entry-credit-store/).

9. Set your asset pricing sources in the config file. PegNet mining supports a few sources by default:

-   [APILayer](https://currencylayer.com/) - Now called Currency Layer. Paid Forex rate service that polls multiple sources.
-   [Exchange Rates API](https://exchangeratesapi.io/) - Free Forex rates API that tracks the European Central Bank rates.
    [Open Exchange](https://openexchangerates.org/) - Forex rates API with a free tier available that provides hourly updates.

To select your desired rate tracking API, you will need to change one of the three options to 1 and the others to 0. You’ll also need to enter the proper API key for your desired method. You may only select a single API for foreign exchange rates.

## Running your Node.

Now that you’ve gone through the setup procedures, it’s time to start mining. To begin, simply run the pegnet command from the repository.

```bash
# To launch mining
pegnet
```

By default, this will launch a single mining thread. This thread will publish three mining entries per 10-minute block at a cost of one entry credit per entry. The USD cost of this activity is roughly \$0.43 per day. Each time the thread publishes, it will choose the three price records with the highest hash values to submit.

If you want to change this default behavior, you can do so by setting some variables when running pegnet.

```
--miners
Allows you to choose the number of mining threads to start. For best performance, this number should not exceed the number of CPU cores on your machine.

--top
Allows you to send more or fewer records per block.
```

Example

```bash
# 4 threads, top 10 per block submitted (10ECs per block)
pegnet --miners=4 --top=10
```

## Performance Reporting

PegNet has a few options that will allow you to track the performance of your miner in comparison to the rest of the community. To check your performance, you can use the performance command.

```bash
pegnet performance IDENTITY --start 0

# Recommend piping through jq

pegnet performance IDENTITY --start 0 | jq

# For the past 100 blocks

pegnet performance prototype --end -100 | jq
```

After running this, you’ll receive a response with the following details:

`block_range`
Tells you which block range you’re getting results from.

`difficulty_placements`
Describes your performance on the hashing challenge. Each number tell you how many times you appeared at least that high in the overall rank among miners. For example, the value next to 25 tells you how many times you were in the top 25 miners by hash value. The count value is the total number of submissions represented.

`grading_placements`
Describes your performance in the median challenge in cases where you were selected in the top 50. Each number tell you how many times you appeared at least that high in the overall rank among miners. For example, the value next to 25 tells you how many times you were in the top 25 miners by median selection. The count value tells you the total number of submission represented.

`rewards`
Tells you the total amount of PNT awarded to the miner during the period that is being tracked.

`submissions`
Tells you the total number of submissions made during the period tracked.
Performance Response Example

```json
{
    "result": {
        "block_range": {
            "end": 10691,
            "start": 0
        },
        "difficulty_placements": {
            "1": 12,
            "5": 36,
            "10": 66,
            "25": 91,
            "50": 91,
            "count": 91,
            "sum": 760
        },
        "grading_placements": {
            "1": 6,
            "2": 12,
            "3": 18,
            "4": 24,
            "5": 30,
            "6": 36,
            "7": 42,
            "8": 48,
            "9": 54,
            "10": 60,
            "11": 66,
            "12": 72,
            "13": 77,
            "14": 81,
            "15": 85,
            "16": 86,
            "17": 87,
            "18": 88,
            "19": 89,
            "20": 90,
            "21": 91,
            "22": 91,
            "23": 91,
            "24": 91,
            "25": 91,
            "26": 91,
            "27": 91,
            "28": 91,
            "29": 91,
            "30": 91,
            "31": 91,
            "32": 91,
            "33": 91,
            "34": 91,
            "35": 91,
            "36": 91,
            "37": 91,
            "38": 91,
            "39": 91,
            "40": 91,
            "41": 91,
            "42": 91,
            "43": 91,
            "44": 91,
            "45": 91,
            "46": 91,
            "47": 91,
            "48": 91,
            "49": 91,
            "50": 91,
            "count": 91,
            "sum": 760
        },
        "rewards": 30000,
        "submissions": 91
    },
    "error": null
}
```