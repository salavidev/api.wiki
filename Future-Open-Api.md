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



## Endpoint - Open Position

Open a new trading position.

### Method: POST

### Content-Type: application/json

### Url: /api/openapi/order/place [Access URL]

### Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|------------|-----------|--------------------------------------------------------------|
| contract_id         | int        | Mandatory | Contract ID                                                  |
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
| posi_id             | string     | Optional  | Position ID for close, increase position, and reverse position |
| reverse_posi        | int        | Optional  |                                                             |
| type                | int        | Mandatory | 1 for regular user, 2 for copy trading user, 3 for trial fund user |
| trigger_type        | int        | Mandatory | 1 for latest price, 2 for index price; currently only supports latest price |
| curt_price          | string     | Optional  | Current price                                                |
| margin_multiple     | int        | Mandatory | Leverage                                                     |
| trigger_price       | string     | Optional  | Trigger price for stop orders                                |
| time                | int        | Mandatory | Current timestamp                                            |
| api_key             | string     | Mandatory | API key                                                      |
| sign                | string     | Mandatory | Digital signature                                            |

### Example Request

```json
{
    "contract_id": 10003,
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
    "api_key": "ju07gzpfg7cpaxvjla3dzlh3e0riv4xw",
    "sign": "5a2910a547d7bfae1bddfb50ecc878f1e"
}
```

### Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the opened position |

### Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": "5246687649737033351"
    }
}
```


## Endpoint - One-click Reverse Position

Reverse an existing trading position with one click.

### Method: POST

### Content-Type: application/json

### Url: /api/openapi/order/place [Access URL]

### Request Parameters

| Name            | Data Type | Category  | Description                                                  |
|-----------------|-----------|-----------|--------------------------------------------------------------|
| contract_id     | int       | Mandatory | Contract ID                                                  |
| side            | int       | Mandatory | Direction: 1 for long, -1 for short                          |
| order_type      | int       | Mandatory | Order type: 1 for limit order, 3 for market order            |
| position_effect | int       | Mandatory | 1 for open, 2 for close                                      |
| margin_type     | int       | Mandatory | 1 for cross margin, 2 for isolated margin                    |
| posi_id         | string    | Mandatory | Position ID of the existing position to be reversed          |
| reverse_posi    | int       | Mandatory | 1 to enable reverse position                                 |
| type            | int       | Mandatory | 1 for regular user, 2 for copy trading user, 3 for trial fund user |
| margin_multiple | int       | Mandatory | Leverage                                                     |
| time            | int       | Mandatory | Timestamp of the request                                     |
| api_key         | string    | Mandatory | API key for authentication                                   |
| sign            | string    | Mandatory | Digital signature                                            |

### Example Request

```json
{
    "contract_id": 10003,
    "side": 1,
    "order_type": 3,
    "position_effect": 1,
    "margin_type": 1,
    "posi_id": "1",
    "reverse_posi": 1,
    "type": 1,
    "margin_multiple": 100,
    "time": 1721629409,
    "api_key": "ju07gzpfg7cpaxvjla3dzlh3e0riv4xw",
    "sign": "5a2910a547d7bfae1bddfb50ecc878f1e"
}
```

### Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the reversed position |

### Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": "5246687649737033351"
    }
}
```

## Endpoint - Increase Position

Increase an existing trading position.

### Method: POST

### Content-Type: application/json

### Url: /api/openapi/order/place [Access URL]

### Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|-----------|-----------|--------------------------------------------------------------|
| contract_id         | int       | Mandatory | Contract ID                                                  |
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
| sign                | string    | Mandatory | Digital signature                                            |

### Example Request

```json
{
    "contract_id": 10003,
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
    "api_key": "ju07gzpfg7cpaxvjla3dzlh3e0riv4xw",
    "sign": "5a2910a547d7bfae1bddfb50ecc878f1e"
}
```

### Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the increased position |

### Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": "5246687649737033351"
    }
}
```
## Endpoint - Close Position

Close an existing trading position.

### Method: POST

### Content-Type: application/json

### Url: /api/openapi/order/place [Access URL]

### Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|------------|-----------|--------------------------------------------------------------|
| contract_id         | int        | Mandatory | Contract ID                                                  |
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
| sign                | string     | Mandatory | Digital signature                                            |

### Example Request

```json
{
    "contract_id": 10003,
    "special_type": 16,
    "side": -1,
    "order_type": 3,
    "quantity": 1,
    "position_effect": 2,
    "margin_type": 1,
    "posi_id": "524668755471245318",
    "type": 1,
    "margin_multiple": 100,
    "sign": "c9d7a02e379a796f04f16078cc9bfacc"
}
```

### Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the closed position |

### Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": "5246694711099475591"
    }
}
```

## Endpoint - Place Conditional Order

Place a conditional order in the trading system.

### Method: POST

### Content-Type: application/json

### Url: /api/openapi/order/place [Access URL]

### Request Parameters

| Name            | Data Type | Category  | Description                                                                                                   |
|-----------------|-----------|-----------|---------------------------------------------------------------------------------------------------------------|
| contract_id     | int       | Mandatory | Contract ID                                                                                                   |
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
| sign            | string    | Mandatory | Digital signature for authentication                                                                          |

### Example Request

```json
{
    "contract_id": 10003,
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
    "sign": "c7b82dbefc0b7dbc8944ca6369aad71e"
}
```

### Response Descriptions

| Name    | Data Type | Category  | Description            |
|---------|-----------|-----------|------------------------|
| code    | int       | Mandatory | 0 = success            |
| message | string    | Mandatory | Response message       |
| data    | object    | Mandatory | Response data object   |
| - uuid  | string    | Mandatory | Unique identifier for the conditional order |

### Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "uuid": ""
    }
}
```

## Endpoint - Order List

Retrieve the list of placed orders.

### Method: POST

### Content-Type: application/json

### Url: /api/openapi/order/order_list [Access URL]

### Request Parameters

| Name        | Data Type | Category  | Description                        |
|-------------|-----------|-----------|------------------------------------|
| platform_id | int       | Mandatory | Platform ID                        |
| contract_id | int       | Mandatory | Contract ID                        |
| page        | int       | Mandatory | Page number                        |
| page_size   | int       | Mandatory | Number of orders per page          |
| time        | int       | Mandatory | Timestamp of the request           |
| sign        | string    | Mandatory | Digital signature for authentication |

### Example Request

```json
{
    "platform_id": 0,
    "contract_id": 0,
    "page": 1,
    "page_size": 15,
    "time": 1722258915,
    "sign": "47c55b1b6199b6eb478e185e230a1b06"
}
```

### Response Descriptions

| Name          | Data Type | Category  | Description                          |
|---------------|-----------|-----------|--------------------------------------|
| code          | int       | Mandatory | 0 = success                          |
| message       | string    | Mandatory | Response message                     |
| data          | object    | Mandatory | Response data object                 |
| - list        | array     | Mandatory | List of orders                       |
| -- contract_id | int       | Mandatory | Contract ID                          |
| -- order_id   | string    | Mandatory | Order ID                             |
| -- client_order_id | string | Optional | Client Order ID                       |
| -- price      | string    | Mandatory | Order price                          |
| -- quantity   | string    | Mandatory | Order quantity                       |
| -- left_quantity | string | Mandatory | Remaining quantity                    |
| -- side       | int       | Mandatory | Order side: 1 for buy, -1 for sell   |
| -- place_timestamp | int | Mandatory | Order placement timestamp            |
| -- match_amt  | string    | Optional  | Matched amount                       |
| -- match_price | string  | Optional  | Matched price                        |
| -- match_quantity | string | Optional | Matched quantity                     |
| -- order_status | int    | Mandatory | Order status: 1 for new, 2 for filled, 3 for partially filled, 4 for canceled, 5 for pending cancel, 6 for expired |
| -- frozen_price | string | Mandatory | Frozen price                         |
| -- order_sub_type | int  | Optional  | Order subtype                        |
| -- stop_price | string  | Optional  | Stop price                           |
| -- stop_condition | int  | Optional  | Stop condition                       |
| -- position_effect | int | Mandatory | Position effect: 1 for open, 2 for close |
| -- margin_multiple | int | Mandatory | Margin multiple (leverage)           |
| -- margin_type | int    | Mandatory | Margin type: 1 for cross, 2 for isolated |
| -- init_margin_rate | string | Optional | Initial margin rate                   |
| -- fc_order_id | string | Optional  | Follow copy order ID                  |
| -- fee_rate  | string    | Optional  | Fee rate                             |
| -- contract_unit | string | Optional | Contract unit                         |
| -- delta_price | string | Optional  | Delta price                           |
| -- avg_price  | string    | Optional  | Average price                        |
| -- order_type | int       | Mandatory | Order type: 1 for limit, 3 for market |
| -- posi_id    | string    | Optional  | Position ID                          |
| -- is_follow  | int       | Optional  | Is follow order                      |
| -- follow_id  | string    | Optional  | Follow ID                            |
| -- follow_order_id | string | Optional | Follow order ID                      |
| -- followed_posi_id | string | Optional | Followed position ID                 |
| -- stop_profit_price | string | Optional | Stop profit price                    |
| -- stop_loss_price | string | Optional | Stop loss price                      |
| -- close_profit_lose | string | Optional | Close profit/loss                    |
| -- fee       | string    | Optional  | Fee                                  |
| -- type      | int       | Mandatory | User type: 1 for regular, 2 for copy trading, 3 for trial fund |
| - metadata    | object    | Mandatory | Metadata object                      |
| -- page       | int       | Mandatory | Page number                          |
| -- page_size  | int       | Mandatory | Page size                            |
| -- total_size | int       | Mandatory | Total size                           |

### Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "list": [
            {
                "contract_id": 10003,
                "order_id": "5246727261415097991",
                "client_order_id": "",
                "price": "3500",
                "quantity": "1",
                "left_quantity": "1",
                "side": -1,
                "place_timestamp": 1722258914659708,
                "match_amt": "0",
                "match_price": "",
                "match_quantity": "",
                "order_status": 2,
                "frozen_price": "3500",
                "order_sub_type": 1,
                "stop_price": "0",
                "stop_condition": 0,
                "position_effect": 1,
                "margin_multiple": 100,
                "margin_type": 1,
                "init_margin_rate": "0.01",
                "fc_order_id": "",
                "fee_rate": "",
                "contract_unit": "0.1",
                "delta_price": "0",
                "avg_price": "",
                "order_type": 1,
                "posi_id": "524672726141509638",
                "is_follow": 0,
                "follow_id": "",
                "follow_order_id": "",
                "followed_posi_id": "",
                "stop_profit_price": "",
                "stop_loss_price": "",
                "close_profit_lose": "",
                "fee": "",
                "type": 1
            }
        ],
        "metadata": {
            "page": 0,
            "page_size": 0,
            "total_size": 0
        }
    }
}
```

## Endpoint - Cancel Order

Cancel a specific order.

### Method: POST

### Content-Type: application/json

### Url: /api/openapi/order/cancel [Access URL]

### Request Parameters

| Name        | Data Type | Category  | Description                        |
|-------------|-----------|-----------|------------------------------------|
| contract_id | int       | Mandatory | Contract ID                        |
| order_id    | string    | Mandatory | Order ID to be canceled            |
| time        | int       | Mandatory | Timestamp of the request           |
| sign        | string    | Mandatory | Digital signature for authentication |

### Example Request

```json
{
    "contract_id": 10003,
    "order_id": "5246727261415097991",
    "time": 1722259056,
    "sign": "59b0a23f8a3a89dadf84a9f9d8e832be"
}
```

### Response Descriptions

| Name    | Data Type | Category  | Description         |
|---------|-----------|-----------|---------------------|
| code    | int       | Mandatory | 0 = success         |
| message | string    | Mandatory | Response message    |
| data    | object    | Optional  | Response data object |

### Example Response

```json
{
    "code": 0,
    "message": "SUCCESS",
    "data": {}
}
```