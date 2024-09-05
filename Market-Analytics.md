# User Buy Stats
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/user_buy_stats  
Content-Type: application/json  
```json
{}
```
or no body
## response
```json
{
  "data": {
    "average_price": 96.74305677821248,
    "max_price": 117.1858672135132,
    "min_price": 65.01017502258789
  },
  "message": "User's buying stats successfully retrieved",
  "status": "ok"
}
```
# User Sell Stats
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/user_sell_stats  
Content-Type: application/json  
```json
{}
```
or no body
## response
```json
{
  "data": {
    "average_price": 43.52736802276524,
    "max_price": 44.156117222635416,
    "min_price": 41.641120423154725
  },
  "message": "User's selling stats successfully retrieved",
  "status": "ok"
}
```
# User Buy History
## Description
The value of time_frame can be one of:
- "Day1" - The price history over the past day separated into 5 minute intervals
- "Week1" - The price history over the past week separated into 1 hour intervals
- "Month1" - The price history over the past month separated into 1 day intervals
- "Month3" - The price history over the past 3 months separated into 1 day intervals
- "Month6" - The price history over the past 6 months separated into 1 day intervals
- "Year1" - The price history over the past year separated into 1 day intervals
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/buy_history_stat  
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
      "price": 94.69800111751175,
      "timestamp": "2024-09-04 09:25:00 UTC"
    },
    {
      "price": 97.42474199844607,
      "timestamp": "2024-09-04 09:30:00 UTC"
    }
  ],
  "message": "Successfully retrieved user buy history",
  "status": "ok"
}
```
# User Sell History
## Description
The value of time_frame can be one of:
- "Day1" - The price history over the past day separated into 5 minute intervals
- "Week1" - The price history over the past week separated into 1 hour intervals
- "Month1" - The price history over the past month separated into 1 day intervals
- "Month3" - The price history over the past 3 months separated into 1 day intervals
- "Month6" - The price history over the past 6 months separated into 1 day intervals
- "Year1" - The price history over the past year separated into 1 day intervals
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/sell_history_stat  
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
      "price": 43.52736802276524,
      "timestamp": "2024-09-04 09:30:00 UTC"
    }
  ],
  "message": "Successfully retrieved user sell history",
  "status": "ok"
}
```
# User Bought Units vs. Sold Units
## request
_requires JWT token for access_  
POST https://market.amplify.org.za/bought_vs_sold_stat  
Content-Type: application/json  
```json
{}
```
or no body
## response
```json
{
  "data": {
    "units_bought": 961.2267760566511,
    "units_sold": 53.77443499499369
  },
  "message": "Successfully retrieved user bought and sold units",
  "status": "ok"
}
```