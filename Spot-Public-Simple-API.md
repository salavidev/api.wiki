### Host: [https://api.salavi.com](https://api.salavi.com)
##
### Endpoint 1 - /pairs (Overview)

  The /pairs endpoint provides a summary on cryptoasset trading pairs available on the exchange.

  Url: /api/spot/v1/public/simple/pairs [[Access URL]](https://api.salavi.com/api/spot/v1/public/simple/pairs)

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-df22a293-7fff-8455-9b76-dca14fde17b7"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">endpoint response description:</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
ticker_id | string | Mandatory | Identifier of a ticker with delimiter to separate base/target, eg. btc_usdt
base | string | Mandatory | Symbol/Currency code/Contract Address of a the base cryptoasset, eg. btc
target | string | Mandatory | Symbol/Currency code/Contract Address of the target cryptoasset, eg. eth
</div></b>

```
[{
		"ticker_id": "btc_usdt",
		"base": "btc",
		"target": "usdt"
	},
	{
		"ticker_id": "eth_usdt",
		"base": "eth",
		"target": "usdt"
	},
	{
		"ticker_id": "bnb_usdt",
		"base": "bnb",
		"target": "usdt"
	}
]
```

##
### Endpoint 2 - /tickers (Market Info)

  The /tickers endpoint provides 24-hour pricing and volume information on each market pair available on an exchange.

  Url: /api/spot/v1/public/simple/tickers  [[Access URL]](https://api.salavi.com/api/spot/v1/public/simple/tickers)

  <meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-4f2b5e1d-7fff-00a6-7cff-3c02666e55a0"><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
ticker_id | string | Mandatory | Identifier of a ticker with delimiter to separate base/target, eg. btc_usdt
base_currency | string | Mandatory | Symbol/Currency code/Contract Address of a the base cryptoasset, eg. btc
target_currency | string | Mandatory | Symbol/Currency code/Contract Address of the target cryptoasset, eg. usdt
last_price | decimal | Mandatory | Last transacted price of base currency based on given target currency (unit in base or target)eg.X = ?1 base = X targetX base = 1 target
base_volume | decimal | Mandatory | 24 hour trading volume for the pair (unit in base)
target_volume | decimal | Mandatory | 24 hour trading volume for the pair (unit in target)
bid | decimal | Recommended | Current highest bid price
ask | decimal | Recommended | Current lowest ask price
high | decimal | Recommended | Rolling 24-hours highest transaction price
low | decimal | Recommended | Rolling 24-hours lowest transaction price

</div></b>

```
[{
		"ticker_id": "eth_usdt",
		"base_currency": "eth",
		"target_currency": "usdt",
		"last_price": "1575.73",
		"base_volume": "2592",
		"target_volume": "4062729.82",
		"bid": "1549.87",
		"ask": "1578.29",
		"high": "1575.73",
		"low": "1567.66"
	},
	{
		"ticker_id": "bnb_usdt",
		"base_currency": "bnb",
		"target_currency": "usdt",
		"last_price": "207.7",
		"base_volume": "17313",
		"target_volume": "3586698.7",
		"bid": "204.5",
		"ask": "209.3",
		"high": "207.7",
		"low": "207.4"
	}
]
```

##
### Endpoint 3 - /orderbook (Order book depth details)
The /orderbook/ticker_id endpoint is to provide order book information with at least depth = 100 (50 each side) returned for a given market pair/ticker.

Url: /api/spot/v1/public/simple/orderbook?ticker_id=btc_usdt&depth=100 [[Access URL]](https://api.salavi.com/api/spot/v1/public/simple/orderbook?ticker_id=btc_usdt&depth=100)

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-ea4d8b73-7fff-c834-1f80-67fd992b9a3d"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Endpoint parameters:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Type | Status | Description
-- | -- | -- | --
ticker_id | string | Mandatory | A ticker such as "btc_usdt", with delimiter between different cryptoassets
depth | integer | Recommended | Orders depth quantity: [0, 100, 200, 500...]. 0 returns full depth. Depth = 100 means 50 for each bid/ask side.Note that for more liquid or closely priced pairs, the lack of order depth may result in miscalculation of depth/spread.

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b9c0944f-7fff-87f3-0242-25ede90d9a64"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Order book response descriptions:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
ticker_id | string | Mandatory | A pair such as "btc_usdt", with delimiter between different cryptoassets
timestamp | timestamp | Recommended | Unix timestamp in milliseconds for when the last updated time occurred.
bids | decimal | Mandatory | An array containing 2 elements. The offer price and quantity for each bid order
asks | decimal | Mandatory | An array containing 2 elements. The ask price and quantity for each ask order

</div></b>

```
{
	"ticker_id": "",
	"timestamp": "1697026262655",
	"bids": [
		[
			"27214.20",
			"0.06000"
		],
		[
			"27192.76",
			"0.10273"
		],
		[
			"27159.72",
			"0.06472"
		]
	],
	"asks": [
		[
			"27289.50",
			"0.00001"
		],
		[
			"27318.88",
			"0.10000"
		],
		[
			"27334.06",
			"0.09200"
		]
	]
}
```

##
### Endpoint 4 - /historical_trades (Historical Data)

The /historical_trades/ticker_id is used to return data on historical completed trades for a given market pair.

Url: /api/spot/v1/public/simple/historical_trades?ticker_id=btc_usdt&limit=50 [[Access URL]](https://api.salavi.com/api/spot/v1/public/simple/historical_trades?ticker_id=btc_usdt&limit=50)

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-29c180e3-7fff-28e2-8af8-d61615919bd6"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Endpoint parameters:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
ticker_id | string | Mandatory | A pair such as "BTC_ETH", with delimiter between different cryptoassets
type | string | Mandatory | To indicate nature of trade - buy/sell
limit | integer | Recommended | Number of historical trades to retrieve from time of query. [0, 50, 100, 200, 500]. 0 returns full history.


</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-55a0ac59-7fff-be47-9724-726ad57e72fb"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">/historical_trades response descriptions:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
trade_id | integer | Mandatory | A unique ID associated with the trade for the currency pair transactionNote: Unix timestamp does not qualify as trade_id.
price | decimal | Mandatory | Transaction price of base asset in target currency.
base_volume | decimal | Mandatory | Transaction amount in base pair volume.
target_volume | decimal | Mandatory | Transaction amount in target pair volume.
trade_timestamp | timestamp | Mandatory | Unix timestamp in milliseconds for when the transaction occurred.
type | string | Mandatory | Used to determine the type of the transaction that was completed.Buy – Identifies an ask that was removed from the order book.Sell – Identifies a bid that was removed from the order book.

</div></b>

```
{
	"buy": [{
			"trade_id": 456694,
			"price": "27190.85",
			"base_volume": "0.00912",
			"target_volume": "247.98",
			"trade_timestamp": "1697025662",
			"type": "buy"
		},
		{
			"trade_id": 456693,
			"price": "27196.08",
			"base_volume": "0.00909",
			"target_volume": "247.21",
			"trade_timestamp": "1697025657",
			"type": "buy"
		}
	],
	"sell": [{
		"trade_id": 456691,
		"price": "27197.61",
		"base_volume": "0.00001",
		"target_volume": "0.27",
		"trade_timestamp": "1697025647",
		"type": "sell"
	}]
}
```