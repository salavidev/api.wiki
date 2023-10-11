### Host: https://api.salavi.com
<br /><br />
### Endpoint 1 - /pairs (Overview)

  The /pairs endpoint provides a summary on cryptoasset trading pairs available on the exchange.

  Url: /api/spot/v1/public/simple/pairs

  [#Access URL](https://api.salavi.com/api/spot/v1/public/simple/pairs)

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-df22a293-7fff-8455-9b76-dca14fde17b7"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">endpoint response description:</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
ticker_id | string | Mandatory | Identifier of a ticker with delimiter to separate base/target, eg. btc_usdt
base | string | Mandatory | Symbol/Currency code/Contract Address of a the base cryptoasset, eg. btc
target | string | Mandatory | Symbol/Currency code/Contract Address of the target cryptoasset, eg. eth
</div></b>

<br /><br />
### Endpoint 2 - /tickers (Market Info)

  The /tickers endpoint provides 24-hour pricing and volume information on each market pair available on an exchange.

  Url: /api/spot/v1/public/simple/tickers

  [#Access URL](https://api.salavi.com/api/spot/v1/public/simple/tickers)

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
  