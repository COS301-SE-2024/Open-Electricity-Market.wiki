# Register
## request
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
## response
```json
{
  "data": {
    "token": "<your JWT>"
  },
  "status": "ok",
  "message": "New user added"
}
```
# Login
## request
POST https://market.amplify.org.za/login  
Content-Type: application/json  
```json
{
  "email": "<your@email.address>",
  "password": "<password>"
}
```
## response
```json
{
  "data": {
    "token": "<your JWT>"
  },
  "status": "ok",
  "message": "User logged in"
}
```
# Token refresh
## request
_requires JWT token to access_  
POST https://market.amplify.org.za/token_refresh  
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
    "token": "<your new JWT>"
  },
  "message": "Token refreshed",
  "status": "ok"
}
```
# User details
## request
_requires JWT token to access_  
POST https://market.amplify.org.za/user_details  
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
    "credit": 900.0,
    "email": "<your@email.address>",
    "first_name": "<your first name>",
    "last_name": "<your last name>"
  },
  "message": "User details successfully retrieved",
  "status": "ok"
}
```
# Add funds
## request
_requires JWT token to access_  
POST https://market.amplify.org.za/add_funds  
Content-Type: application/json  
```json
{
  "funds": 1000.0
}
```
## response
```json
{
  "status": "ok",
  "message": "Funds added"
}
```
# Withdraw funds
## request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/remove_funds  
Content-Type: application/json  
```json
{
  "funds": 100.0
}
```
## response
```json
{
  "status": "ok",
  "message": "Funds removed"
}
```
# Remove account
## request
_requires "session_id" cookie to be set_  
POST https://market.amplify.org.za/remove_account  
Content-Type: application/json  
```json
{}
```
or  
no body
## response
```json
{
  "message": "Account successfully deleted",
  "status": "ok"
}
```