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
    "token" : ""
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
### Add Appliances
#### request
POST https://agent.amplify.org.za/add_appliance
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
### Get Availible Generators
#### request
POST https://agent.amplify.org.za/availible_generators
Content-Type: application/json  
```json
{}
```
#### response
```json
{
    "generators": [
        {
            "SolarPanel": "Home"
        },
        {
            "SolarPanel": "Industrial"
        },
        {
            "WindTurbine": "Small"
        },
        {
            "WindTurbine": "Medium"
        },
        {
            "WindTurbine": "Large"
        },
        {
            "NuclearReactor": "PWR"
        },
        {
            "NuclearReactor": "BWR"
        },
        {
            "NuclearReactor": "AGR"
        },
        {
            "NuclearReactor": "FNR"
        },
        {
            "NuclearReactor": "PHWR"
        },
        {
            "NuclearReactor": "HTGR"
        },
        {
            "NuclearReactor": "LWGR"
        },
        {
            "DieselGenerator": "Home"
        },
        {
            "DieselGenerator": "Industrial"
        },
        {
            "PetrolGenerator": "Home"
        },
        {
            "PetrolGenerator": "Industrial"
        },
        {
            "CoalGenerator": "Small"
        },
        {
            "CoalGenerator": "Medium"
        },
        {
            "CoalGenerator": "Large"
        },
        {
            "HydraulicTurbine": "Small"
        },
        {
            "HydraulicTurbine": "Medium"
        },
        {
            "HydraulicTurbine": "Large"
        }
    ]
}
```
### Add generators
#### request
POST https://agent.amplify.org.za/add_generators
Content-Type: application/json  
```json
{
    "email": "koos@example.com",
    "node_id": "",
    "generators": [
        {
            "generator_type": {
                "NuclearReactor": "BWR"
            },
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
    "message": "Succesfully added generators",
    "status": "ok"
}
```
### Set Session Id
#### request
POST https://agent.amplify.org.za/set_session
Content-Type: application/json  
```json
{
    "email" : "koos@example.com",
    "token" : ""
}
```
#### response
```json
{
    "data": {},
    "message": "Succesfully set session id",
    "status": "ok"
}
```
### Get curves
#### request
POST https://agent.amplify.org.za/get_curve
Content-Type: application/json  
```json
{
    "email": "koos@example.com",
    "node_id" : "a70c4a7a-9d0d-4851-bb24-07a149f6c92a"
}
```
#### response
```json
{
    "data": {
        "consumption": "{\"Acctive\":{\"grid_detail\":{\"circuit\":0,\"consumer\":17},\"consumption_curve\":{\"curves\":[{\"appliance_type\":\"WashingMachine\",\"on_periods\":[{\"start\":15.0,\"end\":800.0}]},{\"appliance_type\":\"Dishwasher\",\"on_periods\":[{\"start\":15.0,\"end\":800.0}]}]}}}",
        "production": "{\"Acctive\":{\"grid_detail\":{\"circuit\":0,\"consumer\":17},\"consumption_curve\":{\"curves\":[{\"appliance_type\":\"WashingMachine\",\"on_periods\":[{\"start\":15.0,\"end\":800.0}]},{\"appliance_type\":\"Dishwasher\",\"on_periods\":[{\"start\":15.0,\"end\":800.0}]}]}}}"
    },
    "message": "Here is the detail",
    "status": "ok"
}
}
```
### Get consumed vs produced
#### request
POST https://agent.amplify.org.za/get_consumed_produced
Content-Type: application/json  
```json
{
    "node_id" : "dc91dd36-9d39-4eec-8929-a7508d0a4275"
}
```
#### response
```json
{
    "data": {
        "consumed": 0.0,
        "produced": 0.0
    },
    "message": "Here is the detail",
    "status": "ok"
}
```