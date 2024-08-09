# API Endpoints
## User Management
### register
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
### login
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
### add_funds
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
### remove_funds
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
## Node Node Management
### add_node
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
### get_nodes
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
## Market Interaction