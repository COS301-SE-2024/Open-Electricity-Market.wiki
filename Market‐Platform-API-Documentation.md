# API Endpoints
## User Management
### Register
#### request
POST https://market.amplify.org.za/register  
Content-Type: application/json  
```json
{
  "email": "<your@email.address>",
  "first_name": "<your first name>",
  "last_name": "<your last name>",
  "password": "<password>"
}
```
#### response
```json
{
  "data": {
    "session_id": "<your session_id>"
  },
  "status": "ok",
  "message": "New user added"
}
```
& "session_id" cookie
### Login
#### request
POST https://market.amplify.org.za/login  
Content-Type: application/json  
```json
{
  "email": "<your@email.address>",
  "password": "<password>"
}
```
#### response
```json
{
  "data": {
    "session_id": "<your session_id>"
  },
  "status": "ok",
  "message": "User logged in"
}
```
& "session_id" cookie
### User details
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/user_details  
Content-Type: application/json  
```json
{}
```
or  
no body
#### response
```json
{
  "data": {
    "credit": 900.0,
    "email": "<your@email.address>",
    "first_name": "<your first name>",
    "last_name": "<your last name>"
  },
  "message": "User details successfully retrieved",
  "status": "ok"
}
```
### Add funds
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/add_funds  
Content-Type: application/json  
```json
{
  "funds": 1000.0
}
```
#### response
```json
{
  "status": "ok",
  "message": "Funds added"
}
```
### Withdraw funds
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/remove_funds  
Content-Type: application/json  
```json
{
  "funds": 100.0
}
```
#### response
```json
{
  "status": "ok",
  "message": "Funds removed"
}
```
### Remove account
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/remove_account  
Content-Type: application/json  
```json
{}
```
or  
no body
#### response
```json
{
  "message": "Account successfully deleted",
  "status": "ok"
}
```
## Node Management
### Add node
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/add_node  
Content-Type: application/json  
```json
{
  "name": "Business",
  "location_x": 28,
  "location_y": -26.5
}
```
#### response
```json
{
  "message": "New Node Added",
  "status": "ok"
}
```
### Get nodes
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/get_nodes  
Content-Type: application/json  
```json
{
  "limit": 10
}
```
#### response
```json
{
  "data": [
    {
      "name": "Home 1",
      "node_id": "<Node's unique ID>"
    },
    {
      "name": "Solar Home",
      "node_id": "<Node's unique ID>"
    },
    {
      "name": "Business",
      "node_id": "<Node's unique ID>"
    },
  ],
  "message": "List of nodes successfully retrieved",
  "status": "ok"
}
```
### Node details
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/node_details  
Content-Type: application/json  
```json
{
  "node_id": "<Node's unique ID>" 
}
```
### response
```json
{
  "data": {
    "location_x": 28.0,
    "location_y": -26.5,
    "name": "Business",
    "node_id": "<Node's unique ID>",
    "units_to_consume": 0.0,
    "units_to_produce": 0.0
  },
  "message": "Node details retrieved succesfully",
  "status": "ok"
}
```
### Update produced units
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/update_produced_units  
Content-Type: application/json
```json
{
  "units": 10.0,
  "node_id": "<Node's unique ID>"
}
```
#### response
```json
{
  "message": "Units updated",
  "status": "ok"
}
```
### Update consumed units
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/update_consumed_units  
Content-Type: application/json  
```json
{
  "units": 10.0,
  "node_id": "<Node's unique ID>"
}
```
#### response
```json
{
  "message": "Units updated",
  "status": "ok"
}
```
### remove_node
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/remove_node  
Content-Type: application/json  
```json
{
  "node_id": "<Node's unique ID>"
}
```
#### response
```json
{
  "message": "Node successfully removed",
  "status": "ok"
}
```
## Market Interaction
### Price view
#### request
_**does not** require "session_id" cookie to be set_  
POST https://market.amplify.org.za/price_view  
Content-Type: application/json  
```json
{}
```
or  
no body
#### response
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
### Price history
#### request
_**does not** require "session_id" cookie to be set_  
POST https://market.amplify.org.za/price_history  
Content-Type: application/json  
```json
{
  "hours": 24
}
```
#### response
```json
{
  "data": [
    {
      "price": 97.0,
      "timestamp": "2024-08-07 07:05:47.446761 UTC"
    },
    {
      "price": 97.0,
      "timestamp": "2024-08-07 07:05:47.460088 UTC"
    },
    {
      "price": 96.0,
      "timestamp": "2024-08-07 07:05:48.592262 UTC"
    },
    {
      "price": 96.0,
      "timestamp": "2024-08-07 07:05:50.690417 UTC"
    },
    {
      "price": 96.0,
      "timestamp": "2024-08-07 07:05:51.663197 UTC"
    }
  ],
  "message": "Successfully retrieved price",
  "status": "ok"
}
```
### Buy order
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/buy_order  
Content-Type: application/json  
```json
{
  "node_id": "<Node's unique ID>",
  "min_price": 90.0,
  "max_price": 100.0,
  "units": 10.0
}
```
#### response
```json
{
  "message": "Buy order created successfully.",
  "status": "ok"
}
```
### Sell order
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/sell_order  
Content-Type: application/json
```json
{
  "node_id": "<Node's unique ID>",
  "min_price": 90.0,
  "max_price": 100.0,
  "units": 10.0
}
```
#### response
```json
{
  "message": "Sell order created successfully",
  "status": "ok"
}
```
### List open buy orders
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/list_open_buys  
Content-Type: application/json  
```json
{}
```
or  
no body
#### response
```json
{
  "data": [
    {
      "filled_units": 0.0,
      "order_id": 0,
      "max_price": 100.0,
      "min_price": 90.0,
      "last_transacted_price": 90.0
      "sought_units": 10.0,
    }
  ],
  "message": "Successfully retrieved open buy orders",
  "status": "ok"
}
```
### List open sell orders
#### request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/list_open_sells  
Content-Type: application/json  
```json
{}
```
or  
no body
#### response
```json
{
  "data": [
    {
      "claimed_units": 0.0,
      "offered_units": 10.0,
      "order_id": 0,
      "max_price": 100.0,
      "min_price": 90.0,
      "last_transacted_price": 90.0
    }
  ],
  "message": "Successfully retrieved open sell orders",
  "status": "ok"
}
```
### Estimate sell fee
#### request
_**does not** require "session_id" cookie to be set_  
POST https://market.amplify.org.za/estimate_sell_fee  
Content-Type: application/json
```json
{
  "units": 20.0,
  "price": 100.0
}
```
#### response
```json
{
  "data": {
    "fee": 1.064161995
  },
  "message": "Sell fee estimation",
  "status": "ok"
}
```
### Estimate buy fee
#### request
_**does not** require "session_id" cookie to be set_  
POST https://market.amplify.org.za/estimate_buy_fee  
Content-Type: application/json
```json
{
  "units": 20.0,
  "price": 100.0
}
```
#### response
```json
{
  "data": {
    "fee": 1.064161995
  },
  "message": "Buy fee estimation",
  "status": "ok"
}
```
### List all open buy orders
#### request
_**does not** require "session_id" cookie to be set_  
POST https://market.amplify.org.za/all_open_buy 
Content-Type: application/json
```json
{
  "limit": 10
}
```
#### response
```json
{
  "data": [
    {
      "filled_units": 0.8414709848078965,
      "last_transacted_price": 0.0,
      "max_price": 66.86898966841919,
      "min_price": 46.86898966841919,
      "order_id": 90,
      "sought_units": 3.9202105880789273
    },
    {
      "filled_units": 2.082865070696272,
      "last_transacted_price": 0.0,
      "max_price": 80.45613742212251,
      "min_price": 60.45613742212251,
      "order_id": 92,
      "sought_units": 3.0054034213002514
    }
  ],
  "message": "Successfully retrieved open buy orders",
  "status": "ok"
}
```
### List all open sell orders
#### request
_**does not** require "session_id" cookie to be set_  
POST https://market.amplify.org.za/all_open_sell 
Content-Type: application/json
```json
{
  "limit": 10
}
```
#### response
```json
{
  "data": [
    {
      "claimed_units": 0.0,
      "last_transacted_price": 0.0,
      "max_price": 159.10397580199603,
      "min_price": 139.10397580199603,
      "offered_units": 0.8414709848078965,
      "order_id": 172
    },
    {
      "claimed_units": 0.17931779783770913,
      "last_transacted_price": 0.0,
      "max_price": 154.75911437919706,
      "min_price": 134.75911437919706,
      "offered_units": 0.8414709848078965,
      "order_id": 173
    }
  ],
  "message": "Successfully retrieved open sell orders",
  "status": "ok"
}
```