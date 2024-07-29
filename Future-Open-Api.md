## Endpoint - Open Position

Open a new trading position.

### Method: POST

### Content-Type: application/json

### Url: /api/contract/v1/open_position [Access URL]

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

### Url: /api/contract/v1/reverse_position [Access URL]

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

### Url: /api/contract/v1/increase_position [Access URL]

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

### Url: /api/contract/v1/close_position [Access URL]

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

### Url: /api/contract/v1/place_conditional_order [Access URL]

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
## Endpoint - Open Position

Open a new trading position.

### Method: POST

### Content-Type: application/json

### Url: /api/contract/v1/open_position [Access URL]

### Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|------------|-----------|--------------------------------------------------------------|
| contract_id         | int        | Mandatory | Contract ID                                                  |
| special_type        | int        | Mandatory | Order type:                                                  |
|                     |            |           | - 1: Regular limit order to open a position                  |
|                     |            |           | - 2: Limit order + preset stop-profit and stop-loss to open a position |
|                     |            |           | - 60: Limit order with preset stop-profit and stop-loss; not currently used |
|                     |            |           | - 3: Regular market order to open a position                 |
|                     |            |           | - 4: Market order + preset stop-profit and stop-loss to open a position |
|                     |            |           | - 61: Existing position stop-loss market close; initiated from job during stop-loss |
|                     |            |           | - 62: Existing position stop-profit market close; initiated from job during stop-profit |
|                     |            |           | - 5: Limit order plan                                        |
|                     |            |           | - 7: Market order plan                                       |
|                     |            |           | - 11: Existing position + one-click reverse                  |
|                     |            |           | - 12: Existing position + stop-profit and stop-loss; used when calling the stop_loss_profit API |
|                     |            |           | - 13: Existing position + increase position + limit order    |
|                     |            |           | - 14: Existing position + increase position + market order   |
|                     |            |           | - 15: Existing position + close position + limit order       |
|                     |            |           | - 16: Existing position + close position + market order; includes market order to close all positions |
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

### Url: /api/contract/v1/reverse_position [Access URL]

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

### Url: /api/contract/v1/increase_position [Access URL]

### Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|-----------|-----------|--------------------------------------------------------------|
| contract_id         | int       | Mandatory | Contract ID                                                  |
| special_type        | int       | Mandatory | Order type:                                                  |
|                     |           |           | - 1: Regular limit order to open a position                  |
|                     |           |           | - 2: Limit order + preset stop-profit and stop-loss to open a position |
|                     |           |           | - 60: Limit order with preset stop-profit and stop-loss; not currently used |
|                     |           |           | - 3: Regular market order to open a position                 |
|                     |           |           | - 4: Market order + preset stop-profit and stop-loss to open a position |
|                     |           |           | - 61: Existing position stop-loss market close; initiated from job during stop-loss |
|                     |           |           | - 62: Existing position stop-profit market close; initiated from job during stop-profit |
|                     |           |           | - 5: Limit order plan                                        |
|                     |           |           | - 7: Market order plan                                       |
|                     |           |           | - 11: Existing position + one-click reverse                  |
|                     |           |           | - 12: Existing position + stop-profit and stop-loss; used when calling the stop_loss_profit API |
|                     |           |           | - 13: Existing position + increase position + limit order    |
|                     |           |           | - 14: Existing position + increase position + market order   |
|                     |           |           | - 15: Existing position + close position + limit order       |
|                     |           |           | - 16: Existing position + close position + market order; includes market order to close all positions |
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

### Url: /api/contract/v1/close_position [Access URL]

### Request Parameters

| Name                | Data Type | Category  | Description                                                  |
|---------------------|------------|-----------|--------------------------------------------------------------|
| contract_id         | int        | Mandatory | Contract ID                                                  |
| special_type        | int        | Mandatory | Order type:                                                  |
|                     |            |           | - 1: Regular limit order to open a position                  |
|                     |            |           | - 2: Limit order + preset stop-profit and stop-loss to open a position |
|                     |            |           | - 60: Limit order with preset stop-profit and stop-loss; not currently used |
|                     |            |           | - 3: Regular market order to open a position                 |
|                     |            |           | - 4: Market order + preset stop-profit and stop-loss to open a position |
|                     |            |           | - 61: Existing position stop-loss market close; initiated from job during stop-loss |
|                     |            |           | - 62: Existing position stop-profit market close; initiated from job during stop-profit |
|                     |            |           | - 5: Limit order plan                                        |
|                     |            |           | - 7: Market order plan                                       |
|                     |            |           | - 11: Existing position + one-click reverse                  |
|                     |            |           | - 12: Existing position + stop-profit and stop-loss; used when calling the stop_loss_profit API |
|                     |            |           | - 13: Existing position + increase position + limit order    |
|                     |            |           | - 14: Existing position + increase position + market order   |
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

### Url: /api/contract/v1/place_conditional_order [Access URL]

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