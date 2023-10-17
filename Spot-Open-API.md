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
token | string | Mandatory | open api token
secret_key | string | Mandatory | open api secret key
sign | string | Mandatory | digital signature for network communication data
data | object | Mandatory | coin : <br /> base : <br /> side : <br /> time_from <br /> time_to <br /> page <br /> page_size <br /> type: <br /> hide_cancel : 
  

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