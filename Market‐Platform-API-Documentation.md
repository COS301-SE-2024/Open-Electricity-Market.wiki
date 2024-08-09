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
_requires "session_id" cookie_  
POST https://market.amplify.org.za/user_details  
Content-Type: application/json  
```json
{}
```
or no body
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
_requires "session_id" cookie_  
POST https://market.amplify.org.za/remove_account  
Content-Type: application/json  
```json
{}
```
or no body
#### response
```json
{
  "message": "Account successfully deleted",
  "status": "ok"
}
```
## Node Node Management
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
      "node_id": "<node's unique ID>"
    },
    {
      "name": "Solar Home",
      "node_id": "<node's unique ID>"
    },
    {
      "name": "Business",
      "node_id": "<node's unique ID>"
    },
  ],
  "message": "List of nodes successfully retrieved",
  "status": "ok"
}
```
### Node details
#### request
_requires "session_id" cookie_  
POST https://market.amplify.org.za/node_details  
Content-Type: application/json  
```json
{
  "node_id": "a5bc1637-4cdd-431c-a350-d702714397a6" 
}
```
### response
```json
{
  "data": {
    "location_x": 100.0,
    "location_y": 100.0,
    "name": "Business",
    "node_id": "a5bc1637-4cdd-431c-a350-d702714397a6",
    "units_to_consume": 0.0,
    "units_to_produce": 0.0
  },
  "message": "Node details retrieved succesfully",
  "status": "ok"
}
```
## Market Interaction
### Price view
#### request
_**does not** require "session_id" cookie_  
POST https://market.amplify.org.za/price_view  
Content-Type: application/json  
```json
{}
```
or no body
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