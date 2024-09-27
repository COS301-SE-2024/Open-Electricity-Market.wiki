# Price view
## request
_**does not** require JWT token for access_  
POST https://market.amplify.org.za/price_view  
Content-Type: application/json  
```json
{}
```
or  
no body
## response
```json
{
  "data": {
    "price": 96.0,
    "timestamp": "2024-08-07 07:05:51.663197 UTC"
  },
  "message": "Successfully retrieved price",
  "status": "ok"
}
```
# Price history
## Description
The value of time_frame can be one of:
- "Day1"   - The price history over the past day separated into 5 minute intervals
- "Week1"  - The price history over the past week separated into 1 hour intervals
- "Month1" - The price history over the past month separated into 1 day intervals
- "Month3" - The price history over the past 3 months separated into 1 day intervals
- "Month6" - The price history over the past 6 months separated into 1 day intervals
- "Year1"  - The price history over the past year separated into 1 day intervals
## request
_**does not** require JWT token for access_  
POST https://market.amplify.org.za/price_history  
Content-Type: application/json  
```json
{
  "time_frame": "Day1"
}
```
## response
```json
{
  "data": [
    {
      "price": 94.98262196208557,
      "timestamp": "2024-09-03 12:55:00 UTC"
    },
    {
      "price": 96.30879083058387,
      "timestamp": "2024-09-03 13:00:00 UTC"
    },
    {
      "price": 81.23734758530863,
      "timestamp": "2024-09-03 13:05:00 UTC"
    },
    {
      "price": 81.77671746779912,
      "timestamp": "2024-09-03 13:10:00 UTC"
    },
    {
      "price": 72.87334377432393,
      "timestamp": "2024-09-03 13:55:00 UTC"
    },
    {
      "price": 72.87334377432393,
      "timestamp": "2024-09-03 14:00:00 UTC"
    },
    {
      "price": 78.92512956649317,
      "timestamp": "2024-09-03 14:10:00 UTC"
    },
    {
      "price": 78.5294097297989,
      "timestamp": "2024-09-03 14:15:00 UTC"
    },
    {
      "price": 72.87334377432393,
      "timestamp": "2024-09-03 17:45:00 UTC"
    },
    {
      "price": 85.7584338237512,
      "timestamp": "2024-09-03 17:50:00 UTC"
    },
    {
      "price": 108.69133122205226,
      "timestamp": "2024-09-03 17:55:00 UTC"
    },
    {
      "price": 77.22674439277664,
      "timestamp": "2024-09-03 18:00:00 UTC"
    },
    {
      "price": 86.15244212004819,
      "timestamp": "2024-09-03 18:05:00 UTC"
    },
    {
      "price": 107.14524972903894,
      "timestamp": "2024-09-03 18:10:00 UTC"
    },
    {
      "price": 85.07515204737265,
      "timestamp": "2024-09-03 18:15:00 UTC"
    },
    {
      "price": 65.01017502258789,
      "timestamp": "2024-09-04 06:50:00 UTC"
    }
  ],
  "message": "Successfully retrieved price history",
  "status": "ok"
}
```
# Buy order
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/buy_order  
Content-Type: application/json  
```json
{
  "node_id": "<Node's unique ID>",
  "price": 100.0,
  "units": 10.0
}
```
## response
```json
{
  "message": "Buy order created successfully",
  "status": "ok"
}
```
# Sell order
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/sell_order  
Content-Type: application/json
```json
{
  "node_id": "<Node's unique ID>",
  "price": 90.0,
  "units": 10.0
}
```
## response
```json
{
  "message": "Sell order created successfully",
  "status": "ok"
}
```
# List open buy orders
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/list_open_buys  
Content-Type: application/json  
```json
{}
```
or  
no body
## response
```json
{
  "data": [
    {
      "filled_units": 0.0,
      "order_id": 0,
      "max_price": 100.0,
      "last_transacted_price": 90.0
      "sought_units": 10.0,
    }
  ],
  "message": "Successfully retrieved open buy orders",
  "status": "ok"
}
```
# List open sell orders
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/list_open_sells  
Content-Type: application/json  
```json
{}
```
or  
no body
## response
```json
{
  "data": [
    {
      "claimed_units": 0.0,
      "offered_units": 10.0,
      "order_id": 0,
      "min_price": 90.0,
      "last_transacted_price": 90.0
    }
  ],
  "message": "Successfully retrieved open sell orders",
  "status": "ok"
}
```
# Estimate sell fee
## request
_**does not** require JWT token for access_  
POST https://market.amplify.org.za/estimate_sell_fee  
Content-Type: application/json
```json
{
  "units": 20.0,
  "price": 100.0
}
```
## response
```json
{
  "data": {
    "fee": 1.064161995
  },
  "message": "Sell fee estimation",
  "status": "ok"
}
```
# Estimate buy fee
## request
_**does not** require JWT token for access_  
POST https://market.amplify.org.za/estimate_buy_fee  
Content-Type: application/json
```json
{
  "units": 20.0,
  "price": 100.0
}
```
## response
```json
{
  "data": {
    "fee": 1.064161995
  },
  "message": "Buy fee estimation",
  "status": "ok"
}
```
# List all open buy orders
## request
_**does not** require JWT token for access_  
POST https://market.amplify.org.za/all_open_buy 
Content-Type: application/json
```json
{
  "limit": 10
}
```
## response
```json
{
  "data": [
    {
      "filled_units": 0.8414709848078965,
      "last_transacted_price": 0.0,
      "max_price": 66.86898966841919,
      "order_id": 90,
      "sought_units": 3.9202105880789273
    },
    {
      "filled_units": 2.082865070696272,
      "last_transacted_price": 0.0,
      "max_price": 80.45613742212251,
      "order_id": 92,
      "sought_units": 3.0054034213002514
    }
  ],
  "message": "Successfully retrieved open buy orders",
  "status": "ok"
}
```
# List all open sell orders
## request
_**does not** require JWT token for access_  
POST https://market.amplify.org.za/all_open_sell 
Content-Type: application/json
```json
{
  "limit": 10
}
```
## response
```json
{
  "data": [
    {
      "claimed_units": 0.0,
      "last_transacted_price": 0.0,
      "min_price": 139.10397580199603,
      "offered_units": 0.8414709848078965,
      "order_id": 172
    },
    {
      "claimed_units": 0.17931779783770913,
      "last_transacted_price": 0.0,
      "min_price": 134.75911437919706,
      "offered_units": 0.8414709848078965,
      "order_id": 173
    }
  ],
  "message": "Successfully retrieved open sell orders",
  "status": "ok"
}
```
# Cancel buy order
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/cancel_buy_order  
Content-Type: application/json
```json
{
  "order_id": "<buy order to be cancelled>"
}
```
## response
```json
{
  "status": "ok", 
  "message": "Order successfully cancelled"
}
```
# Cancel sell order
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/cancel_sell_order  
Content-Type: application/json
```json
{
  "order_id": "<sell order to be cancelled>"
}
```
## response
```json
{
  "status": "ok", 
  "message": "Order successfully cancelled"
}
```