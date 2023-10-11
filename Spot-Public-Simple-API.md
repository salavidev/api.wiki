Host: https://api.salavi.com

Endpoint 1 - /pairs (Overview)

  The /pairs endpoint provides a summary on cryptoasset trading pairs available on the exchange. For example, for Bitcoin (btc):

  Url: /api/spot/v1/public/simple/pairs

  [#Access URL](https://api.salavi.com/api/spot/v1/public/simple/pairs)

  <meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-df22a293-7fff-8455-9b76-dca14fde17b7"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">/pairs endpoint response description:</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
ticker_id | string | Mandatory | Identifier of a ticker with delimiter to separate base/target, eg. BTC_ETH
base | string | Mandatory | Symbol/Currency code/Contract Address of a the base cryptoasset, eg. BTC (Contract address for DEX)
target | string | Mandatory | Symbol/Currency code/Contract Address of the target cryptoasset, eg. ETH (Contract address for DEX)
pool_id | string | Recommended/Mandatory | pool/pair address or unique ID (Mandatory for DEX)

</div></b>

  