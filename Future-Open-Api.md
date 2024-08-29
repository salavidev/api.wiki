## Host: [https://api.salavi.com](https://api.salavi.com)

## Parameter Signature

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

### Python example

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



## Endpoint 1 - Open Position

Open a new trading position.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/place [Access URL]

Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|------------|-----------|--------------------------------------------------------------|
| symbol         | string        | Mandatory | symbol name                                                |
| special_type        | int        | Mandatory | Order type:                                                  |
|                     |            |           | - 1: Regular limit order to open a position                  |
|                     |            |           | - 2: Limit order + preset stop-profit and stop-loss to open a position |
|                     |            |           | - 3: Regular market order to open a position                 |
|                     |            |           | - 4: Market order + preset stop-profit and stop-loss to open a position |
| side                | int        | Mandatory | Opening direction: 1 for long, -1 for short                  |
| order_type          | int        | Mandatory | Order type: 1 for limit order, 3 for market order            |
| quantity            | int        | Mandatory | Number of positions to open or close                         |
| price               | string     | Optional  | Price for limit or stop orders; not used for market orders   |
| stop_profit_price   | string     | Optional  | Stop profit price                                            |
| stop_loss_price     | string     | Optional  | Stop loss price                                              |
| position_effect     | int        | Mandatory | 1 for open, 2 for close                                      |
| margin_type         | int        | Mandatory | 1 for cross margin, 2 for isolated margin                    |
| type                | int        | Mandatory | 1 for regular user, 2 for copy trading user, 3 for trial fund user |
| margin_multiple     | int        | Mandatory | Leverage                                                     |
| time                | int        | Mandatory | Current timestamp                                            |
| api_key             | string     | Mandatory | API key                                                      |
| sign                | string     | Mandatory | The sign parameter is used to encrypt the entire data except for the sign field itself, and then append it                                            |

Example Request

```json
{
    "symbol":"ETH-USDT",
    "special_type": 3,
    "side": 1,
    "order_type": 3,
    "quantity": 1,
    "price": "0",
    "stop_profit_price": "",
    "stop_loss_price": "",
    "position_effect": 1,
    "margin_type": 1,
    "type": 1,
    "margin_multiple": 100,
    "time": 1721629409,
    "api_key": "xxx",
    "sign": "5a2910a547d7bfae1bddfb50ecc878f1e"
}
```

Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the opened position |

Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": "5246687649737033351"
    }
}
```


## Endpoint 2 - One-click Reverse Position

Reverse an existing trading position with one click.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/place [Access URL]

Request Parameters

| Name            | Data Type | Category  | Description                                                  |
|-----------------|-----------|-----------|--------------------------------------------------------------|
| symbol         | string        | Mandatory | symbol name                                                |
| side            | int       | Mandatory | Direction: 1 for long, -1 for short                          |
| special_type        | int        | Mandatory | Order type:                                                  |
|                     |            |           | - 1: Regular limit order to open a position                  |
|                     |            |           | - 2: Limit order + preset stop-profit and stop-loss to open a position |
|                     |            |           | - 3: Regular market order to open a position                 |
|                     |            |           | - 4: Market order + preset stop-profit and stop-loss to open a position |
| order_type      | int       | Mandatory | Order type: 1 for limit order, 3 for market order            |
| position_effect | int       | Mandatory | 1 for open, 2 for close                                      |
| quantity            | int        | Mandatory | Number of positions to open or close                         |
| margin_type     | int       | Mandatory | 1 for cross margin, 2 for isolated margin                    |
| posi_id         | string    | Mandatory | Position ID of the existing position to be reversed          |
| reverse_posi    | int       | Mandatory | 1 to enable reverse position                                 |
| type            | int       | Mandatory | 1 for regular user, 2 for copy trading user, 3 for trial fund user |
| margin_multiple | int       | Mandatory | Leverage                                                     |
| time            | int       | Mandatory | Timestamp of the request                                     |
| api_key         | string    | Mandatory | API key for authentication                                   |
| sign            | string    | Mandatory | The sign parameter is used to encrypt the entire data except for the sign field itself, and then append it                                           |

Example Request

```json
{
    "symbol":"ETH-USDT",
    "side": 1,
    "special_type":3,
    "order_type": 3,
    "quantity":0,
    "position_effect": 1,
    "margin_type": 1,
    "posi_id": "1",
    "reverse_posi": 1,
    "type": 1,
    "margin_multiple": 100,
    "time": 1721629409,
    "api_key": "xxx",
    "sign": "5a2910a547d7bfae1bddfb50ecc878f1e"
}
```

Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the reversed position |

Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": "5246687649737033351"
    }
}
```

## Endpoint 3 - Increase Position

Increase an existing trading position.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/place [Access URL]

Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|-----------|-----------|--------------------------------------------------------------|
| symbol         | string        | Mandatory | symbol name                                                |
| special_type        | int       | Mandatory | Order type:                                                  |
|                     |           |           | - 13: Existing position + increase position + limit order    |
|                     |           |           | - 14: Existing position + increase position + market order   |
| side                | int       | Mandatory | Direction: 1 for long, -1 for short                          |
| order_type          | int       | Mandatory | Order type: 1 for limit order, 3 for market order            |
| quantity            | int       | Mandatory | Number of positions to increase                              |
| price               | string    | Mandatory | Opening price for limit and entrust orders; not used for market orders |
| posi_id             | int       | Mandatory | Position ID of the existing position to be increased         |
| position_effect     | int       | Mandatory | 1 for open, 2 for close                                      |
| margin_type         | int       | Mandatory | 1 for cross margin, 2 for isolated margin                    |
| type                | int       | Mandatory | 1 for regular user, 2 for copy trading user, 3 for trial fund user |
| time                | int       | Mandatory | Timestamp of the request                                     |
| api_key             | string    | Mandatory | API key for authentication                                   |
| sign                | string    | Mandatory | The sign parameter is used to encrypt the entire data except for the sign field itself, and then append it                                            |

Example Request

```json
{
    "symbol":"ETH-USDT",
    "special_type": 3,
    "side": 1,
    "order_type": 3,
    "quantity": 1,
    "price": "0",
    "posi_id": 1,
    "position_effect": 1,
    "margin_type": 1,
    "type": 1,
    "time": 1721629409,
    "api_key": "xxx",
    "sign": "5a2910a547d7bfae1bddfb50ecc878f1e"
}
```

Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the increased position |

Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": "5246687649737033351"
    }
}
```
## Endpoint 4 - Close Position

Close an existing trading position.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/place [Access URL]

Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|------------|-----------|--------------------------------------------------------------|
| symbol         | string        | Mandatory | symbol name                                                |
| special_type        | int        | Mandatory | Order type:                                                  |
|                     |            |           | - 15: Existing position + close position + limit order       |
|                     |            |           | - 16: Existing position + close position + market order; includes market order to close all positions |
| side                | int        | Mandatory | Closing direction: 1 for long, -1 for short                  |
| order_type          | int        | Mandatory | Order type: 1 for limit order, 3 for market order            |
| quantity            | int        | Mandatory | Number of positions to close                                 |
| position_effect     | int        | Mandatory | 1 for open, 2 for close                                      |
| margin_type         | int        | Mandatory | 1 for cross margin, 2 for isolated margin                    |
| posi_id             | string     | Mandatory | Position ID for the position to be closed                    |
| type                | int        | Mandatory | 1 for regular user, 2 for copy trading user, 3 for trial fund user |
| margin_multiple     | int        | Mandatory | Leverage                                                     |
| api_key             | string     | Mandatory | API key                                                      |
| sign                | string     | Mandatory | The sign parameter is used to encrypt the entire data except for the sign field itself, and then append it                                           |

Example Request

```json
{
    "symbol":"ETH-USDT",
    "special_type": 16,
    "side": -1,
    "order_type": 3,
    "quantity": 1,
    "position_effect": 2,
    "margin_type": 1,
    "posi_id": "524668755471245318",
    "type": 1,
    "margin_multiple": 100,
"api_key":"xxx",
    "sign": "c9d7a02e379a796f04f16078cc9bfacc"
}
```

Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the closed position |

Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": "5246694711099475591"
    }
}
```

## Endpoint 5 - Place Conditional Order

Place a conditional order in the trading system.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/place [Access URL]

Request Parameters

| Name            | Data Type | Category  | Description                                                                                                   |
|-----------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------|
| symbol         | string        | Mandatory | symbol name                                                |
| special_type    | int       | Mandatory | Special type: 7 for market plan order                                                                         |
| side            | int       | Mandatory | Direction: 1 for long, -1 for short                                                                           |
| order_type      | int       | Mandatory | Order type: 1 for limit order, 3 for market order                                                             |
| quantity        | int       | Mandatory | Quantity of the order                                                                                         |
| position_effect | int       | Mandatory | 1 for open, 2 for close                                                                                       |
| margin_type     | int       | Mandatory | 1 for cross margin, 2 for isolated margin                                                                     |
| type            | int       | Mandatory | User type: 1 for regular user, 2 for copy trading user, 3 for trial fund user                                  |
| trigger_type    | int       | Mandatory | Trigger type: 1 for latest price, 2 for index price (currently only supports latest price)                     |
| trigger_price   | string    | Mandatory | The price at which the order will be triggered                                                                |
| margin_multiple | int       | Mandatory | Leverage                                                                                                       |
| time            | int       | Mandatory | Timestamp of the request                                                                                       |
| api_key             | string     | Mandatory | API key                                                      |
| sign            | string    | Mandatory | The sign parameter is used to encrypt the entire data except for the sign field itself, and then append it                                                                          |

Example Request

```json
{
    "symbol":"ETH-USDT",
    "special_type": 7,
    "side": 1,
    "order_type": 3,
    "quantity": 2,
    "position_effect": 1,
    "margin_type": 1,
    "type": 1,
    "trigger_type": 1,
    "trigger_price": "3400",
    "margin_multiple": 100,
    "time": 1722257951,
"api_key":"xxx",
    "sign": "c7b82dbefc0b7dbc8944ca6369aad71e"
}
```

Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the conditional order |

Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": ""
    }
}
```

## Endpoint 6 - Order List

Retrieve the list of placed orders.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/order_list [Access URL]

Request Parameters

| Name        | Data Type | Category  | Description                        |
|-------------|-----------|-----------|------------------------------------|
| platform_id | int       | Mandatory | Platform ID                        |
| symbol         | string        | Mandatory | symbol name                                                |
| page        | int       | Mandatory | Page number                        |
| page_size   | int       | Mandatory | Number of orders per page          |
| time        | int       | Mandatory | Timestamp of the request           |
| api_key             | string     | Mandatory | API key                                                      |
| sign        | string    | Mandatory | The sign parameter is used to encrypt the entire data except for the sign field itself, and then append it |

Example Request

```json
{
    "platform_id": 0,
   "symbol":"ETH-USDT",
    "page": 1,
    "page_size": 15,
    "time": 1722258915,
"api_key":"xxx",
    "sign": "47c55b1b6199b6eb478e185e230a1b06"
}
```

Response Descriptions

| Name          | Data Type | Category  | Description                          |
|---------------|-----------|-----------|--------------------------------------|
| code          | int       | Mandatory | 0 = success                          |
| message       | string    | Mandatory | Response message                     |
| data          | object    | Mandatory | Response data object                 |
| - list        | array     | Mandatory | List of orders                       |
| -- contract_id | int       | Mandatory | Contract ID                          |
| -- order_id   | string    | Mandatory | Order ID                             |
| -- price      | string    | Mandatory | Order price                          |
| -- quantity   | string    | Mandatory | Order quantity                       |
| -- side       | int       | Mandatory | Order side: 1 for buy, -1 for sell   |
| -- order_status | int    | Mandatory | Order status: 1 for new, 2 for filled, 3 for partially filled, 4 for canceled, 5 for pending cancel, 6 for expired |
| -- order_type | int       | Mandatory | Order type: 1 for limit, 3 for market |

Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "list": [
            {
                "contract_id": 10003,
                "order_id": "5246727261415097991",
                "price": "3500",
                "quantity": "1",
                "side": -1,
                "order_status": 2,
                "order_type": 1
            }
        ]
    }
}
```

## Endpoint 7 - Cancel Order

Cancel a specific order.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/cancel [Access URL]

Request Parameters

| Name        | Data Type | Category  | Description                        |
|-------------|-----------|-----------|------------------------------------|
| symbol         | string        | Mandatory | symbol name                                                |
| order_id    | string    | Mandatory | Order ID to be canceled            |
| time        | int       | Mandatory | Timestamp of the request           |
| api_key             | string     | Mandatory | API key                                                      |
| sign        | string    | Mandatory | The sign parameter is used to encrypt the entire data except for the sign field itself, and then append it |

Example Request

```json
{
    "symbol":"ETH-USDT",
    "order_id": "5246727261415097991",
    "time": 1722259056,
    "api_key":"xxx",
    "sign": "59b0a23f8a3a89dadf84a9f9d8e832be"
}
```

Response Descriptions

| Name    | Data Type | Category  | Description         |
|---------|-----------|-----------|---------------------|
| code    | int       | Mandatory | 0 = success         |
| message | string    | Mandatory | Response message    |
| data    | object    | Optional  | Response data object |

Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {}
}
```
## Endpoint 8 - Set Stop Profit and Stop Loss

Set or cancel the stop profit and stop loss for a specific position.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/stop_loss_profit [Access URL]

Request Parameters

| Name              | Data Type | Category  | Description                                                                    |
|-------------------|-----------|-----------|--------------------------------------------------------------------------------|
| symbol            | string    | Mandatory | The symbol of the contract to set stop profit and stop loss for (e.g., LINK-USDT)|
| posi_id           | string    | Mandatory | The position ID to which the stop profit and stop loss will be applied          |
| side              | int       | Mandatory | The direction of the position, 1 for long and -1 for short                      |
| stop_profit_price | string    | Optional  | The stop profit price; leave empty to cancel                                    |
| stop_loss_price   | string    | Optional  | The stop loss price; leave empty to cancel                                      |
| api_key           | string    | Mandatory | API key for authentication                                                     |
| sign              | string    | Mandatory | Digital signature for authentication                                           |

Example Request

```json
{
    "symbol": "LINK-USDT",
    "posi_id": "527796775696736262",
    "side": 1,
    "stop_profit_price": "",
    "stop_loss_price": "",
    "api_key": "xxx",
    "sign": "d95a386101c9f93e8bf81994d571011f"
}
```

Response Descriptions

| Name    | Data Type | Category  | Description         |
|---------|-----------|-----------|---------------------|
| code    | int       | Mandatory | 0 = success         |
| message | string    | Mandatory | Response message    |
| data    | object    | Optional  | Response data object |

Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {}
}
```

## Endpoint 8 - Position List (`posi_list`)

This endpoint retrieves a list of positions for a specific contract or trading pair.

Method: POST

Content-Type: application/json

Url: /api/openapi/order/posi_list [Access URL]


Request Parameters

| Name       | Data Type | Category  | Description                                              |
|------------|-----------|-----------|----------------------------------------------------------|
| symbol     | string    | Mandatory | The symbol of the contract to retrieve positions for (e.g., LINK-USDT) |
| page       | int       | Optional  | The page number to retrieve, starting from 1              |
| page_size  | int       | Optional  | The number of positions to retrieve per page              |
| api_key    | string    | Mandatory | API key for authentication                                |
| sign       | string    | Mandatory | Digital signature for authentication                      |

Example Request

```json
{
    "symbol": "LINK-USDT",
    "page": 1,
    "page_size": 20,
    "api_key": "xxx",
    "sign": "xxxxx"
}
```

Response Descriptions

| Name    | Data Type | Category  | Description                                              |
|---------|-----------|-----------|----------------------------------------------------------|
| code    | int       | Mandatory | 0 = success                                              |
| message | string    | Mandatory | Response message                                         |
| data    | object    | Mandatory | Contains the list of positions and metadata              |

`data` Object

| Name      | Data Type | Category  | Description                                              |
|-----------|-----------|-----------|----------------------------------------------------------|
| list      | array     | Mandatory | List of position objects                                 |

`list` Object

| Name                 | Data Type | Category  | Description                                              |
|----------------------|-----------|-----------|----------------------------------------------------------|
| contract_id          | int       | Mandatory | The contract ID                                          |
| margin_type          | int       | Mandatory | 1 for Cross Margin, 2 for Isolated Margin                |
| posi_side            | int       | Mandatory | 1 for long position, -1 for short position               |
| posi_id              | string    | Mandatory | The unique identifier for the position                   |
| init_margin_rate     | string    | Mandatory | The initial margin rate for the position                 |
| margin_multiple      | int       | Mandatory | The leverage multiplier for the position                 |
| maintain_margin_rate | string    | Mandatory | The maintenance margin rate                              |
| init_margin          | string    | Mandatory | The initial margin amount                                |
| extra_margin         | string    | Mandatory | Additional margin amount, if any                         |
| open_amt             | string    | Mandatory | The total amount invested in opening the position        |
| posi_qty             | string    | Mandatory | The quantity of the position                             |
| frozen_open_qty      | string    | Mandatory | The quantity frozen for opening positions                |
| frozen_close_qty     | string    | Mandatory | The quantity frozen for closing positions                |
| posi_status          | int       | Mandatory | The status of the position (1 for open, 2 for closed)    |
| close_profit_lose    | string    | Optional  | The profit or loss from closing the position             |
| contract_unit        | string    | Mandatory | The contract unit size                                   |
| stop_profit_price    | string    | Optional  | The stop profit price, if set                            |
| stop_loss_price      | string    | Optional  | The stop loss price, if set                              |
| is_follow            | int       | Optional  | 0 = Not a follow position, 1 = Follow position           |
| follow_id            | string    | Optional  | The ID of the follow strategy, if applicable             |
| follow_order_id      | string    | Optional  | The order ID for the follow strategy                     |
| followed_posi_id     | string    | Optional  | The position ID of the followed order                    |
| avg_price            | string    | Mandatory | The average opening price of the position                |
| type                 | int       | Mandatory | 1 for standard user, 2 for copy trading user, 3 for demo |
| open_time            | long      | Mandatory | The timestamp when the position was opened               |


Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "list": [
            {
                "contract_id": 10009,
                "margin_type": 1,
                "posi_side": 1,
                "posi_id": "527796775696736262",
                "init_margin_rate": "0.01",
                "margin_multiple": 100,
                "maintain_margin_rate": "0.005",
                "init_margin": "1.13861",
                "extra_margin": "0",
                "open_amt": "113.861",
                "posi_qty": "11",
                "frozen_open_qty": "0",
                "frozen_close_qty": "0",
                "posi_status": 1,
                "close_profit_lose": "0",
                "contract_unit": "1",
                "stop_profit_price": "20",
                "stop_loss_price": "10",
                "is_follow": 0,
                "follow_id": "",
                "follow_order_id": "",
                "followed_posi_id": "",
                "avg_price": "10.351",
                "type": 1,
                "open_time": 1724120993296961
            },
            {
                "contract_id": 10003,
                "margin_type": 1,
                "posi_side": 1,
                "posi_id": "524668556130918406",
                "init_margin_rate": "0.01",
                "margin_multiple": 100,
                "maintain_margin_rate": "0.005",
                "init_margin": "3.38209",
                "extra_margin": "0",
                "open_amt": "338.209",
                "posi_qty": "1",
                "frozen_open_qty": "0",
                "frozen_close_qty": "0",
                "posi_status": 1,
                "close_profit_lose": "0",
                "contract_unit": "0.1",
                "stop_profit_price": "",
                "stop_loss_price": "",
                "is_follow": 0,
                "follow_id": "",
                "follow_order_id": "",
                "followed_posi_id": "",
                "avg_price": "3382.09",
                "type": 1,
                "open_time": 1722256429140008
            }
        ],
        "metadata": {
            "page": 1,
            "page_size": 20,
            "total_size": 2
        }
    }
}
```