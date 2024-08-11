# API Endpoints
### Start Grid
#### request
POST https://grid.amplify.org.za/start  
Content-Type: application/json  
```json
{}
```
#### response
```json
{
"Message":"Grid Started"
}
```
### Get Grid Statistics 
#### request
POST https://grid.amplify.org.za/stats  
Content-Type: application/json  
```json
{}
```
#### response
```json
{
    "total_impedance": 0.0,
    "total_generation": 0.0,
    "consumer_count": 0.0,
    "producer_count": 0.0,
    "user_count": 0.0
}
```
