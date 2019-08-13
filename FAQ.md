# PegNet FAQ

### Is there a PegNet whitepaper?

[White Paper](https://docs.google.com/document/d/1yv1UaOXjJLEYOvPUT_a8RowRqPX_ofBTJuPHmq6mQGQ/edit?usp=sharing)

### What is PegNet?

PegNet is a decentralized, non-custodial network of tokens pegged (stabilized) to different currencies and assets that allows for trading and conversion of value without the need for counterparties. It is a fully auditable, open-source stable coin network using the competition of PoW and external oracles to converge on the prices of currencies and assets.

### Why do assets begin with ‘p’? For example, pUSD, pEUR, pGLD?

The PegNet is launching with 32 assets including 16 major currencies, 4 metals, and 12 cryptocurrencies. Each of these assets stand alone as a cryptocurrency token in the market, and are designated with a leading ‘p’. For example: pUSD is pegged to the US Dollar

### What is the use case of PegNet?

The use cases for pegged assets include payments, payment services, and store of value.

Payments in the broader market require a cryptocurrency denominated in real world currencies like the US dollar, the Euro, Yen, Yuan, etc. The PegNet supports pegged tokens that represent currencies, metals, and other cryptocurrencies (each pegged asset acts as an independent cryptocurrency, but are members of the PegNet assets).

Payment services includes the conversion of the PegNet asset used in payment to the PegNet asset required by the merchant. This allows the customer to pay in pEUR, pGLD, or pBTC, and the merchant can convert the payment to pUSD without a currency exchanger or any other 3rd party.

Traditionally, managing value is difficult and requires attention to the market. The PegNet allows value to be managed against a range of 32 or more assets without involving 2nd or 3rd parties.

The nature of PegNet and its lack of counterparty opens up new implementations for the cryptocurrency industry such as simplified smart contract settlement and novel DEX liquidity mechanisms.

### What blockchain does PegNet utilize?

PegNet is built on top of the Factom Protocol.

### Has a regulatory analysis been performed on PegNet?

[Yes](https://docs.google.com/document/d/1es1_VNGOHhwC_aqoSq_G3bf9LvovRvhGc9XaC8rEu6c/edit?usp=sharing)

### What currencies and assets currently are part of PegNet?

The current proposed set includes:

| Currencies       | Precious Metals | Cryptocurrencies       |
| ---------------- | --------------- | ---------------------- |
| US Dollar        | Gold            | PNT (The PegNet Token) |
| Euro             | Silver          | Bitcoin                |
| Japanese Yen     | Platinum        | Ethereum               |
| British Pound    | Palladium       | Dash                   |
| Canadian Dollar  |                 | Bitcoin Cash           |
| Swiss Franc      |                 | Binance Coin           |
| Indian Rupee     |                 | Stellar                |
| Singapore Dollar |                 | Cardano                |
| Chinese Yuan     |                 | Monero                 |
| Hong Kong Dollar |                 | Zcash                  |
| Tiawanese Dollar |                 | Decred                 |
| Korean Won       |                 | Litecoin               |
| Argentine Peso   |                 | Ravencoin              |
| Brazillian Peso  |                 |                        |
| Phillipine Peso  |                 |                        |
| Mexican Peso     |                 |                        |

### What is PNT?

Peg Network Token (PNT) is the PegNet token that summarizes the value of the set of pegged tokens in the market. The market value of all the pegged assets, divided by the number of existing PNT is used to set the value of PNT prior to exchanges establishing a market price. PNT can be converted into any pegged asset and any pegged asset can be converted into PNT. For example, if the value of one PNT is \$2.00 you could convert it into two pUSD.

Conversion involves burning the asset you are contributing and issuing the asset that you want. This is done in the context of the prices in USD for the assets involved, as determined by market price.

### How is the value of assets like Gold determined by the network?

External oracles are used. In fact, that data is what the miners “mine”. Anyone that wants to mine prices for the PegNet can use their computers to mine price datThis price data collected into an Oracle Price Record (OPR). The OPRs are sorted by Proof of Work (PoW) and the highest 50 are then evaluated for agreement. The record that most agrees with the rest of the 50 records provides the prices for the current block. The top 10 OPRs in the most agreement all receive rewards.

### What are the PegNet’s tokenomics?

Outside of exchange listings, the two onramps into the PegNet are mining PNT and burning FCT (the token of the Factom Protocol) for pFCT. PNT (Peg Network Token) is the PegNet token that summarizes the value of the set of pegged tokens in the market. The market value of all the pegged assets divided by the number of existing PNT is used to set the value of PNT until exchanges set its value. PNT can be burned into any pegged asset. For example, if the value of one PNT is \$2.00 you could burn it into two pUSD (the pegged token for US Dollars). Burning that PNT would reduce the supply of PNT and increase the total value of pegged assets thus increasing the value of remaining PNT. If you burn 100 FCT it creates 100 pFCT. You may then convert the 100 pFCT to pUSD or pBTC or any other asset at the oracle defined market price. When you convert to a new token, the old token is burned (destroyed). Any pegged token may also be burned into PNT.

### Why is PegNet superior to custodian or ethereum smart contract based stable coins?

Reserve based assets do not support the conversion between assets. The user is restricted to the liquidity of the reserve assets held on an exchange. The same is true for Ethereum smart contract based stable coins. Further, reserve based coins are not decentralized, and their viability is defined by the banks and institutions that hold their reserves.

Smart contract based stable coins are decentralized to a great degree, but involve leverage contracts that achieve stability through liquidation when the market pressure is forcing asset prices down. Further, smart contract coins are very complicated and it is hard to understand their implementation.

The PegNet only provides conversions between pegged assets. This is something neither reserve tokens or smart contract tokens can do, provides for payments and payment services, is decentralized, and works in bull and bear markets.

How is price stability maintained on exchanges?  
Via arbitrage. For example, on an exchange, if pUSD dropped to $0.95, then it could be purchased at the discount (thus raising the price) while simultaneously burning pUSD at the $1.00 set by the external oracle within PegNet. With arbitrage, the profits can be left in any asset on the exchanges, such as USD, BTC, or any other asset.

### How many PNT are rewarded per block?

5,000 PNT to 10 different miners. The best miner receives 800, second receives 600, and the other eight receive 450. Block times are 10 minutes (the block time of the Factom Protocol which PegNet is built on top of). The reward per block is not reduced over time.

### How do I start mining?

See the [mining documentation](https://docs.google.com/document/d/1MVK-iR3V6S7IWNAITxaU5EWAPU41kP-Jnm35Cse9-Vc/).

### I want to hold pBTC, pFCT, and pGold. Will I need three separate addresses?

All PegNet assets are based on Factoid addresses. The same Factoid Address holds the ability to sign Factoid transactions, pBTC, pFCT, and pGold transactions. So the Factoid address can be considered the root address that can none the less hold many other balances.

### Why should our exchange list PegNet tokens?

PegNet is a mined token system, so miners do need a place to sell their tokens. Further, PegNet is fueled by arbitrage, which generates trades and liquidity. Because of the arbitrage, Exchanges will make more in transaction fees than with other, more difficult to arbitrage tokens and coins. Because of the flexibility of conversion in the PegNet, some exchanges will eventually support on exchange conversions, adding to liquidity, arbitrage. Such flexibility will encourage merchant and user integration with exchanges.

### I represent an exchange that would like to list PNT or other PegNet tokens. What is the process?

PegNet is not controlled by anyone and cannot pay a listing fee. If you need technical assistance implementing PegNet tokens on your exchange, please ask for help on our [Discord](https://discord.gg/V6T7mCW).

### How do you burn FCT (the token of the Factom Protocol) for pFCT?

You will be able to burn FCT to pFCT by using a special command in the PegNet command line interpreter (pncli). 100 FCT will be converted into 100 pFCT.

### Who controls PegNet?

Nobody controls PegNet. It is a decentralized system built on top of the Factom Protocol. Anyone can contribute to the Core code and run a miner.

### Where can I discuss PegNet with others?

[Discord](https://discord.gg/V6T7mCW) and [Reddit](https://www.reddit.com/r/PegNet/)