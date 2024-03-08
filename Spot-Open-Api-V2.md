###
### Host: [https://api.salavi.com](https://api.salavi.com)
###
##
### Parameter Signature

The request method is `post`, with the header `Content-Type` set to `application/json`. The body of the request is in JSON format.

The body data is as follows:

```javascript
{
    "a": 1,
    "b": [
        "11",
        "22",
        "cc"
    ],
    "c": {
        "b": 2,
        "a": 1
    },
    "d": "d"
}
```
1. Sort the keys of dictionary c
2. The values of `b` and `c` need to be JSON encoded. The value of `b` becomes: `["1", "2", "C"]`, and the value of `c` becomes: `{"a": 1, "b": 2}`.
3. Replace double quotes (`"`) and blank ( ) with an empty string in the values of `b` and `c`. Thus, `b` becomes: `[1,2,C]`, and `c` becomes: `{a:1,b:2}`.
4. Sort the keys at the first level, i.e., `a`, `b`, `c`, `d`.
5. Concatenate strings: in the format key1value1key2value2. The final string is: `a1b[1,2,C]c{a:1,b:2}dd`.
6. Concatenate with a secret key. If the secret key is `hijackxyz`, the result is: `a1b[1,2,C]c{a:1,b:2}ddhijackxyz`.
7. MD5 encryption.

#### Python example

```python
import json
import hashlib

# Original data
data = {
    "a": 1,
    "b": ["11", "22", "cc"],
    "c": {"b": 2, "a": 1},
    "d": "d"
}

# Step 1: Sort the keys of dictionary c
data['c'] = dict(sorted(data['c'].items()))

# JSON encode values in 'b' and 'c'
data['b'] = json.dumps(data['b'])
data['c'] = json.dumps(data['c'])

# Replace double quotes in 'b' and 'c'
data['b'] = data['b'].replace('"', '').replace(' ', '')
data['c'] = data['c'].replace('"', '').replace(' ', '')

# Sort keys at the first level
sorted_keys = sorted(data.keys())

# Concatenate strings
concatenated_string = ''.join([f"{key}{data[key]}" for key in sorted_keys])

# Concatenate key
key = "hijackxyz"
concatenated_string_with_key = concatenated_string + key

# Compute MD5 hash
md5_hash = hashlib.md5(concatenated_string_with_key.encode()).hexdigest()

print(md5_hash)
```


### Endpoint 1 - Order List 

Retrieve Spot Trading Order List.

Method: POST

Content-Type: application/json

  Url: /api/spot/v2/public/open_api/list [[Access URL]](https://api.salavi.com/api/spot/v2/public/open_api/list)


<meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
token | string | Mandatory | Open api token
secret_key | string | Mandatory | Open api secret key
sign | string | Mandatory | Digital signature for network communication data
coin | string | Optional | The target coin for the trade. eg. btc
base | string | Optional | The base coin for the trade. eg. usdt
side | string | Optional | The trading direction, "buy" or "sell".
time_from | number | Optional | The timestamp when the trade started, in seconds.
time_to | number | Optional | The timestamp when the trade ended, in seconds.
page | int | Optional | The page number of the trade data.
page_size | int | Optional | The number of trade data entries per page.
type | int | Optional | Query type: 0 = Historical orders,1 = Current orders,2 = Historical trades,3 = Delivery orders
hide_cancel | int | Optional | Hide canceled orders. 1 yes 2 no
platform | int | Mandatory | 1 pc-web 2 h5 3 ios 4 andriod 5 open-api
language | string | Optional | en-US,ko-KR,zh-CN,zh-TW

```
{
    "token": "abc",
    "secret_key": "abc",
    "sign": "abc",
    "coin": "btc",
    "base": "usdt",
    "side": "buy",
    "time_from": 1696143387,
    "time_to": 1701413787,
    "page": 1,
    "page_size": 20,
    "type": 1,
    "hide_cancel": 1,
    "language": "en-US",
    "platform": 5
}
```

List response descriptions:

<meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
code | number | Mandatory | 0 = success
message | string | Mandatory | 
data | object | Mandatory | count : `The total number of data entries.`<br /> list : `The trading data.`<br /> id : `The order number. `<br />side: `The trading direction.`<br /> created_at : `The time the order was created.` <br /> modify_at: `The time the order was modified."`<br /> price: `Purchase price.` <br /> volume: `Purchase quantity.` <br /> deal_volume : `The quantity that has already been traded.` <br /> deal_price : `The price that has already been traded.` <br /> average_price : `The average price that has already been traded.` <br /> fee : `Transaction fee.` <br /> fee_dt : `Transaction fee discount.` <br /> status : `The order status. 1 = New order 2 = has been executed. 3 = has been partially executed. 4 = has been canceled.5 = pending cancel. 6 = expired `<br /> type : `Query type: 0 = Historical orders,1 = Current orders,2 = Historical trades,3 = Delivery orders` <br / > symbol : `The symbol of the trading pair.` <br /> symbol_name : `The name of the trading pair.` <br /> trigger_status : `Trigger status. 0 - not triggered, 1 triggered` <br /> trigger_args : `Trigger args，Take Profit Price or Stop Loss Price`<br /> trigger_cond : `Trigger cond，0, 1 >= market price, 2 <= market price`
</div></b>

```
{
    "code": 0,
    "message": "Success",
    "data": {
        "count": 2,
        "list": [
            {
                "id": 387042386,
                "side": "BUY",
                "created_at": 1697534161,
                "modify_at": 1697534161,
                "price": "23551",
                "volume": "0.11",
                "deal_volume": "0.000000",
                "deal_price": "0.00",
                "average_price": "0.00",
                "fee": "0.000000",
                "fee_dt": "0.00000000",
                "status": 1,
                "type": 1,
                "symbol": "btcusdt",
                "symbol_name": "btc/usdt",
                "lottery_id": 0,
                "trigger_args": "0",
                "trigger_status": 1,
                "pre_status": 0,
                "pre_type": 0,
                "pre_bail": "",
                "pre_set_vol": "0",
                "pre_real_vol": "0",
                "pre_coin_profit": "0",
                "pre_base_profit": "0"
            },
            {
                "id": 387042294,
                "side": "BUY",
                "created_at": 1697534096,
                "modify_at": 1697534096,
                "price": "23001",
                "volume": "0.51",
                "deal_volume": "0.000000",
                "deal_price": "0.00",
                "average_price": "0.00",
                "fee": "0.000000",
                "fee_dt": "0.00000000",
                "status": 1,
                "type": 1,
                "symbol": "btcusdt",
                "symbol_name": "btc/usdt",
                "lottery_id": 0,
                "trigger_args": "0",
                "trigger_status": 1,
                "pre_status": 0,
                "pre_type": 0,
                "pre_bail": "",
                "pre_set_vol": "0",
                "pre_real_vol": "0",
                "pre_coin_profit": "0",
                "pre_base_profit": "0"
            }
        ]
    }
}
```

### Endpoint 2 - Create Order 

Create a trading order.

Method: POST

Content-Type: application/json

  Url: /api/spot/v2/public/open_api/create [[Access URL]](https://api.salavi.com/api/spot/v2/public/open_api/create)


<meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
token | string | Mandatory | Open api token
secret_key | string | Mandatory | Open api secret key
sign | string | Mandatory | Digital signature for network communication data
side | string | Mandatory | The trading direction. BUY or SELL
type | int | Mandatory | Order type: 1 = Limit, 2 = Market, 3 = Plan
volume | string | Mandatory | Order quantity : 1 = Represents the quantity for buying or selling.2 = For buying, it represents the total price; for selling, it represents the total quantity.
capital_pword | string | Optional | capital password
price | string | Mandatory | Trading price. This parameter is not needed for market orders.
symbol | string | Mandatory | The symbol of the trading pair. eg. btcusdt
platform | int | Mandatory | 1 pc-web 2 h5 3 ios 4 andriod 5 open-api
language | string | Optional | en-US,ko-KR,zh-CN,zh-TW
trigger_cond | int | Optional | 1: >=,2: <=
trigger_args | string | Optional| Trigger args，Take Profit Price or Stop Loss Price


```
{
    "token": "abc",
    "secret_key": "abc",
    "sign": "abc",
    "side": "BUY",
    "type": 1,
    "volume": "0.1",
    "capital_pword": "",
    "price": "22123.1",
    "symbol": "btcusdt",
    "platform": 5,
    "language": "en-US",
    "trigger_cond": 2,
    "trigger_args": "0"
}
```

Create response descriptions:

<meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
code | number | Mandatory | 0 = success
message | string | Mandatory | 
data | object | Mandatory | order_id : `order number`
</div></b>

```
{
    "code": 0,
    "message": "",
    "data": {
        "order_id": 1899726
    }
}
```


### Endpoint 3 - Cancel Order 

Cancellation of orders.

Method: POST

Content-Type: application/json

  Url: /api/spot/v2/public/open_api/cancel [[Access URL]](https://api.salavi.com/api/spot/v2/public/open_api/cancel)

  <meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
token | string | Mandatory | Open api token
secret_key | string | Mandatory | Open api secret key
sign | string | Mandatory | Digital signature for network communication data
platform | int | Mandatory | 1 pc-web 2 h5 3 ios 4 andriod 5 open-api
language | string | Optional | en-US,ko-KR,zh-CN,zh-TW
cancel_all | int | Optional |  cancel all orders:1 yes 2 no
order_type | int | Optional | Order type: 1 = Limit, 2 = Market, 3 = Plan
order | array | Mandatory | array of string: <symbol>:<order_id1>,<order_id2>,...

```
{
    "token": "abc",
    "secret_key": "abc",
    "sign": "abc",
    "platform": 5,
    "language": "en",
    "cancel_all": 1,
    "order_type": 0,
    "order": [
        "btcusdt:121,122,123",
        "ethusdt:221,222,223"
   ]
}
```

Cancel response descriptions:

<meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
code | number | Mandatory | 0 = success
message | string | Mandatory | 
</div></b>

```
{
    "code": 0,
    "message": "",
}
```

### Endpoint 4 - User Balance

Balance of user spot account.

Method: POST

Content-Type: application/json

  Url: /api/spot/v2/public/open_api/user/balance[[Access URL]](https://api.salavi.com/api/spot/v2/public/open_api/user/balance)

  <meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
token | string | Mandatory | Open api token
secret_key | string | Mandatory | Open api secret key
sign | string | Mandatory | Digital signature for network communication data
platform | int | Mandatory | 1 pc-web 2 h5 3 ios 4 andriod 5 open-api
language | string | Optional | en-US,ko-KR,zh-CN,zh-TW
```
{
    "token": "abc",
    "secret_key": "abc",
    "sign": "abc",
    "platform": 5,
    "language": "zh-CN"
}
```
The user balance response descriptions:

<meta charset="utf-8"><b style="font-weight:normal;" ><div dir="ltr" style="margin-left:0pt;" align="left">

Name | Data Type | Category | Description
-- | -- | -- | --
code | number | Mandatory | 0 = success
message | string | Mandatory | 
data | object | Mandatory | 
</div></b>

The field of `data` description:

Name | Data Type | Category | Description
-- | -- | -- | --
total_balance_symbol |string | Mandatory | The symbol of total balance
total_balance | string | Mandatory | The total balance
total_balance_usdt | string | Mandatory | The total balance priced in USDT
icon_usdt | string | Mandatory | The Icon of USDT coin
total_lock_balance_usdt | string | Mandatory | The total lock balance priced in USDT.
all_coin_map | array | Mandatory | The list of all coins

The field of `all_coin_map` description

Name | Data Type | Category | Description
-- | -- | -- | --
coin_symbol |string | Mandatory | The symbol of coin
normal_balance |string | Mandatory | Available balance.
lock_balance |string | Mandatory | Frozen balance.
lockup_balance |string | Mandatory | Locked balance.
withdraw_balance | string | Mandatory | Withdrawal in process balance.
total_lock_balance | string | Mandatory | Total frozen balance.
can_lockup | bool | Mandatory | Can locked
can_unlockup | bool | Mandatory | Can unlocked
is_lockup_coin | bool | Mandatory | Is locked coin
total_balance |string | Mandatory | The total balance
total_balance |string | Mandatory | The total balance
deposit_address | string | Mandatory | the Deposit address
i_coin | string | Mandatory | The icon of coin
full_name | string | Mandatory | The full name of coin
st_hide | string | Mandatory | Is ST hide coin
is_hot | bool | Mandatory | Is hot coin
usdt_valuation | string | Mandatory | The total balance priced in USDT
```
{
    "code": 0,
    "message": "Success",
    "data": {
        "total_balance_symbol": "BTC",
        "total_balance": "0.34299049",
        "total_balance_usdt": "22837.8174",

        "icon_usdt": "",
        "total_lock_balance_usdt": "",
        "all_coin_map": [
            {
                "coin_symbol": "btc",
                "normal_balance": "0.03887954",
                "lock_balance": "0.000625",
                "lockup_balance": "0",
                "withdraw_balance": "0",
                "total_lock_balance": "0.000625",
                "can_lockup": true,
                "can_unlockup": true,
                "is_lockup_coin": false,
                "total_balance": "0.03950454",
                "btc_valuation": "0.03950454",
                "deposit_address": "",
                "i_coin": "https://pic-1256941443.file.myqcloud.com/coin/1539228302277989493.png",
                "full_name": "Bitcoin",
                "st_hide": false,
                "is_hot": true,
                "usdt_valuation": "2630.38622634"
            }
        ]
    }
}
```