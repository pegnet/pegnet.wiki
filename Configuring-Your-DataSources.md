## Disclaimer

As a pegnet miner you are solely responsible for compliance with the applicable terms of service of any data sources used in connection with the pegnet network. It is your obligation to comply with ToS and applicable laws.

# Configuring DataSources

Since all miners are oracles for the pegnet network, the miner software needs to make calls to external data sources in order to form it's oracle price records. The datasources that the codebase supports is expanding all the time, and if you want to include a new data source please raise an issue in the github repo.

As a miner, you are responsible for acquiring accurate and dependable data. The `pegnet` command has some options to help you figure out how to setup your config, but first let's explore the config file.

The oracle section of the config file will look somthing like this:
```ini
[Oracle]

  # Must get a key from here https://apilayer.com/
  APILayerKey=CHANGEME
  # Must get an api key here https://openexchangerates.org/
  OpenExchangeRatesKey=CHANGEME
  # Must get an api key here https://coinmarketcap.com/api/
  CoinMarketCapKey=CHANGEME
  # Must get an api key here https://1forge.com/forex-data-api
  1ForgeKey=CHANGEME


# This section must ONLY include data sources and their priorities. Any configuration
# related to a source should be specified in the [Oracle] section.
# -1 == disabled
[OracleDataSources]
  # Always rank this the highest at 0. It pegs USD at 1USD = 1USD.
  # This is not a website, this is a hardcoded '1'. Don't change this
  FixedUSD=0

  # ----------------
  # Paid Sources
  APILayer=-1
  1Forge=-1

  # ----------------
  # Free sources, signup required
  CoinMarketCap=-1
  #   Hourly data for the commodities
  OpenExchangeRates=9

  # ----------------
  #  Free sources, no signup required
  FreeForexAPI=3
  AlternativeMe=1
  CoinCap=-1

  #   Web scraping, rank it low
  Kitco=-1
```

The `[Oracle]` section includes all the configuration needed for the data sources, such as API keys. Some of these data sources are paid, some are free but require signups, and some are free. The most dependable data sources are the paid options, and this will grow in importance when conversions are release in pM2. If you are using a source that requires a key, you can place it in the `CHANGEME` spot.

The other section is the `[OracleDataSources]`. This is the ranking of your data sources. Data sources are ranked in priority order from lowest to highest. The data source `FixedUSD=0` is a great example of this. Because 1 USD is always 1 USD, we don't need to make an external call to learn this. So we set `FixedUSD` to priority 0. It will always be used first, and this data source will never fail! 

The priority ranking is used in the case a data source does fail. If for example, we had this:
```
CoinMarketCap=1
CoinCap=2
```
Our miner would request prices from `CoinMarketCap`, and if the api call failed, `CoinCap` would then be used. It does this by walking through all the assets needed, and attempting the api calls in order of their ranking. Don't worry about rate limits, we only make 1 api call per 10min, even if the data source supports more than 1 asset. If you are curious what your miner is doing, we can use the `datasources` utility built into the `pegnet` binary. This is what it will look like using the full example config above (not the CoinMarketCap example).

```
$ pegnet datasources --config defaultconfig.ini
Data sources in priority order
	FixedUSD:0, AlternativeMe:1, FreeForexAPI:3, OpenExchangeRates:9

Assets and their data source order. The order left to right is the fallback order.
	 USD (3) : FixedUSD -> FreeForexAPI -> OpenExchangeRates
	 EUR (2) : FreeForexAPI -> OpenExchangeRates
	 JPY (2) : FreeForexAPI -> OpenExchangeRates
	 GBP (2) : FreeForexAPI -> OpenExchangeRates
	 CAD (2) : FreeForexAPI -> OpenExchangeRates
	 CHF (2) : FreeForexAPI -> OpenExchangeRates
	 INR (2) : FreeForexAPI -> OpenExchangeRates
	 SGD (2) : FreeForexAPI -> OpenExchangeRates
	 CNY (2) : FreeForexAPI -> OpenExchangeRates
	 HKD (2) : FreeForexAPI -> OpenExchangeRates
	 KRW (2) : FreeForexAPI -> OpenExchangeRates
	 BRL (2) : FreeForexAPI -> OpenExchangeRates
	 PHP (2) : FreeForexAPI -> OpenExchangeRates
	 MXN (2) : FreeForexAPI -> OpenExchangeRates
	 XAU (2) : FreeForexAPI -> OpenExchangeRates
	 XAG (2) : FreeForexAPI -> OpenExchangeRates
	 XPD (1) : OpenExchangeRates
	 XPT (1) : OpenExchangeRates
	 XBT (2) : AlternativeMe -> OpenExchangeRates
	 ETH (1) : AlternativeMe
	 LTC (1) : AlternativeMe
	 RVN (1) : AlternativeMe
	 XBC (1) : AlternativeMe
	 FCT (1) : AlternativeMe
	 BNB (1) : AlternativeMe
	 XLM (1) : AlternativeMe
	 ADA (1) : AlternativeMe
	 XMR (1) : AlternativeMe
	DASH (1) : AlternativeMe
	 ZEC (1) : AlternativeMe
	 DCR (1) : AlternativeMe

```

If for some reason we are missing a datasource for some assets, you will see this:
```
	 XBT (0) : NO DATASOURCE!
```

A miner with `NO DATASOURCE!` will be unable to win any PNT. So it's important to ensure your config has all assets covered. If you only have 1 data source listed for an asset, you are solely relying on the dependability of that source. Having backup sources will help your miner be more reliable. If you are missing a data source, we can find out which data sources support that asset, and choose one of them. The above `XBT (0) : NO DATASOURCE!` means we missing `XBT` (Bitcoin). Let's find who supports that:

```
$ pegnet datasources XBT
Asset : XBT
Datasources : [CoinMarketCap 1Forge CoinCap]
```

`CoinMarketCap`, `1Forge`, and `CoinCap` are options that support `XBT`. So we can configure one of them.

We can also look at which assets a data source supports.
```
$ pegnet datasources 1Forge
Datasource : 1Forge
Datasource URL : https://1forge.com
Supported peg pricing
	EUR
	JPY
	GBP
	CAD
	CHF
	SGD
	HKD
	MXN
	XAU
	XAG
	XBT
	XBC
	LTC
	ETH
	DASH
```

# Advanced Configuration

When ranking data sources, you might realize that ranking 1 over the other might be better for some assets, but not for others. If you wish to change the ordering for a specific asset, we can do that! But you must be careful, there is no protection from messing this up. So approach with caution.

This example shows how to specify an order of the asset `XBT`. We can change the order of any asset here to any comma-separated list of data sources. The data source must be enabled for this to work.
```
[OracleAssetDataSourcesPriority]
  # Example to overrride BTC order
  XBT=CoinMarketCap,OpenExchangeRates,CoinCap
```