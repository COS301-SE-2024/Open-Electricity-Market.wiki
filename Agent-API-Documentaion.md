# API Endpoints
### Get Available Appliances
#### request
POST https://agent.amplify.org.za/availible_appliances
Content-Type: application/json  
```json
{}
```
#### response
```json
{
    "Appliances": [
        "WashingMachine",
        "Router",
        "Vacuum",
        "Dishwasher",
        "Boiler",
        "HairPurifier",
        "SoundSystem",
        "Printer3d",
        "CoffeeMachine",
        "PhoneCharger",
        "Fridge",
        "Radiator",
        "Dehumidifier",
        "MicroWaveOven",
        "Laptop",
        "Tv",
        "Screen",
        "SolarPanel",
        "Fan",
        "AirConditioner",
        "Computer",
        "Printer",
        "Dryer",
        "Freezer"
    ]
}
```
### Add agent
#### request
POST https://agent.amplify.org.za/add_agent
Content-Type: application/json  
```json
{
    "email" : "koos@example.com",
    "password" : "some_pass@123"
}
```
#### response
```json
{
    "data": {},
    "message": "Succesfully added agent",
    "status": "ok"
}
```
```
### Add Appliances
#### request
POST https://agent.amplify.org.za/add_agent
Content-Type: application/json  
```json
{
    "email": "koos@example.com",
    "node_id": "",
    "appliances": [
        {
            "appliance_type": "WashingMachine",
            "on_periods": [
                {
                    "start": 15.0,
                    "end": 800.0
                }
            ]
        }
    ]
}
```
#### response
```json
{
    "data": {},
    "message": "Succesfully added Appliances",
    "status": "ok"
}
```