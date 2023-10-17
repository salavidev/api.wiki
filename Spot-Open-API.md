###
### Host: [https://api.salavi.com](https://api.salavi.com)
##
### Endpoint 1 - Order List 

Retrieve Spot Trading Order List.

Method: POST

Content-Type: application/json

  Url: /api/spot/v1/public/open_api/list [[Access URL]](https://api.salavi.com/api/spot/v1/public/open_api/list)


<meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
token | string | Mandatory | Open api token
secret_key | string | Mandatory | Open api secret key
sign | string | Mandatory | Digital signature for network communication data
data | object | Mandatory | coin : `The target coin for the trade. eg. btc`<br /> base : `The base coin for the trade. eg. usdt`<br /> side : `The trading direction, "buy" or "sell".`<br /> time_from : `The timestamp when the trade started, in seconds.`<br /> time_to : `The timestamp when the trade ended, in seconds.`<br /> page : `The page number of the trade data.`<br /> page_size : `The number of trade data entries per page.`<br /> type : `Query type: 0 = Historical orders,1 = Current orders,2 = Historical trades,3 = Delivery orders`<br /> hide_cancel : `Hide canceled orders.`
  

</div></b>

```
{
	"token": "abc",
	"secret_key": "abc",
	"sign": "abc",
	"data": {
		"coin": "btc",
		"base": "usdt",
		"side": "buy",
		"time_from": 1696143387,
		"time_to": 1701413787,
		"page": 1,
		"page_size": 20,
		"type": 1,
		"hide_cancel": true
	}
}
```