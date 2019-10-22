### Requires
 - Synced factomd access
# Acquiring Entry Credits
The pegnet miner will be submitting entries into the Factom blockchain. These entries cost Entry Credits ([What's an Entry Credit?](https://docs.factomprotocol.org/protocol-overview-2#2-token-system)), which can be acquired by burning FCT or purchasing them from someone else such as https://ec.de-facto.pro/. A note about entry credits is that they are non-transferable, meaning once an EC address owns them, they cannot be traded or exchanged for anything. They can only be used. 1 EC == $0.001

To either burn or buy them, we will need an entry credit address. So let's start by running the wallet that we downloaded earlier.
```
# If your factomd is at localhost, you do not need to add the `-s localhost:8088`. You can change that for a remote node
./factom-walletd -s localhost:8088
```
(If you are storing large quantities of FCT or EC, you might want to learn about security best practices, for small amounts, ensuring your machine's 8089 port is not accessible outside the machine is enough)

Once the wallet is running, it will begin talking to the factomd. From here we can use `factom-cli` (downloaded earlier) to create a new entry credit address.
```
./factom-cli newecaddress
```

If you missed the response, you can always look at your addresses with:
```
./factom-cli listaddresses
```

Once you have your EC address (mine is `EC3NtgqAqAHrP7PdVZU4jz3k4bpxunGg5Arg7wBTkuitnvMTgooG`), we need to get fund it with some ECs.

## Option 1: Convert FCT to EC

To get FCT, you must purchase them, probably through an exchange. An exchange does not allow you to convert to EC's directly, so you can use one of the various wallet solutions to store FCT and convert them to EC at your address:

- [Enterprise Wallet](https://docs.factomprotocol.org/wallets/enterprise-wallet)
  - Note this wallet can only support FCT transactions and EC buying. It will not support FCt -> pFCT conversions, or any other pegnet conversions.
- [MyFactomWallet (browser based)](https://docs.factomprotocol.org/wallets/myfactomwallet)
  - Ledger Support
- factom-walletd (command line app)
  - If you intend to use pegnet for more than mining (conversions + txs), then you should use this wallet.
- [Paper Wallet](https://docs.factomprotocol.org/wallets/paper-wallet)

Through any of these options, you must withdraw FCT to an address you own, then convert those FCT to EC via a transaction. 

## Option 2: Buy ECs through a store

https://ec.de-facto.pro/ is a store hosted by De Facto, an [authority node operator](https://factomize.com/how-to-apply-to-be-a-factom-authority-node-operator/). There you can provide an EC address and they will fund it for you, allowing you to pay with conventional means.

***
| Previous | Begining | Next |
|:----------:|:----:|:-----:|
|[Installation](./Installation) | [Mining](./Mining) |  [Running Pegnet Miner](./Running-Pegnet-Miner) |
