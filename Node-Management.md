# Add node
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/add_node  
Content-Type: application/json  
```json
{
  "name": "Business",
  "location_x": 28,
  "location_y": -26.5
}
```
## response
```json
{
  "message": "New Node Added",
  "status": "ok"
}
```
# Get nodes
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/get_nodes  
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
# Node details
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/node_details  
Content-Type: application/json  
```json
{
  "node_id": "<Node's unique ID>" 
}
```
## response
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
# Update produced units
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/update_produced_units  
Content-Type: application/json
```json
{
  "units": 10.0,
  "node_id": "<Node's unique ID>"
}
```
## response
```json
{
  "message": "Units updated",
  "status": "ok"
}
```
# Update consumed units
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/update_consumed_units  
Content-Type: application/json  
```json
{
  "units": 10.0,
  "node_id": "<Node's unique ID>"
}
```
## response
```json
{
  "message": "Units updated",
  "status": "ok"
}
```
# Remove Node
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/remove_node  
Content-Type: application/json  
```json
{
  "node_id": "<Node's unique ID>"
}
```
## response
```json
{
  "message": "Node successfully removed",
  "status": "ok"
}
```