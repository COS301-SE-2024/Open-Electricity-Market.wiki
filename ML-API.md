# Predict price
## request
POST https://ml.amplify.org.za/price_predict  
Content-Type: application/json
```json
{
  "total_impedance": 84000.0,
  "consumer_voltage": 240.0,
  "transmission_line_voltage": 300000.0,
  "generator_voltage": 240.0,
  "current_hour": 13,
  "current_minute": 22,
  "time_frame": 12
}
```
## response
```json
{
  "data": {
    "price_list": [
      {
        "hour": 13,
        "minute": 22,
        "price": 67.75297123934148
      }
    ],
    "best": {
      "hour": 15,
      "minute": 4,
      "price": 67.63661640235253
    }
  },
  "status": "ok",
  "message": "Successfully retrieved price prediction"
}
```