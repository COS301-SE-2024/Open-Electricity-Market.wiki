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
_requires JWT token for access_

POST https://agent.amplify.org.za/add_agent
Content-Type: application/json  
```json
{
    "email" : "koos@example.com",
    "password" : "some_pass@123",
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
_requires JWT token for access_

POST https://agent.amplify.org.za/add_appliances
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
    "message": "Successfully added Appliances",
    "status": "ok"
}
```
### Get Available Generators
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
_requires JWT token for access_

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
    "message": "Successfully set session id",
    "status": "ok"
}
```
### Get curves
#### request
_requires JWT token for access_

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
        "consumption": [
            {
                "appliance": "computer",
                "data": 88.55517205833304
            },
            {
                "appliance": "computer",
                "data": 78.61898340771589
            },
            {
                "appliance": "computer",
                "data": 76.37323794638874
            },
            {
                "appliance": "computer",
                "data": 74.97411194969136
            },
            {
                "appliance": "computer",
                "data": 75.2744747515431
            },
            {
                "appliance": "computer",
                "data": 75.17173115493797
            },
            {
                "appliance": "computer",
                "data": 74.29766041541197
            },
            {
                "appliance": "computer",
                "data": 72.0815627611109
            },
            {
                "appliance": "computer",
                "data": 69.23516798425904
            },
            {
                "appliance": "computer",
                "data": 67.29907477376545
            },
            {
                "appliance": "computer",
                "data": 67.40242521790108
            },
            {
                "appliance": "computer",
                "data": 67.66313304567878
            },
            {
                "appliance": "computer",
                "data": 67.96414964166648
            },
            {
                "appliance": "computer",
                "data": 67.652623058333
            },
            {
                "appliance": "computer",
                "data": 72.19129129444408
            },
            {
                "appliance": "computer",
                "data": 78.5449587027778
            },
            {
                "appliance": "computer",
                "data": 80.49713275802446
            },
            {
                "appliance": "computer",
                "data": 83.97653817283921
            },
            {
                "appliance": "computer",
                "data": 89.46595035185165
            },
            {
                "appliance": "computer",
                "data": 98.69101321851812
            },
            {
                "appliance": "computer",
                "data": 122.35237260833344
            },
            {
                "appliance": "computer",
                "data": 147.39315476666687
            },
            {
                "appliance": "computer",
                "data": 159.6526917944453
            },
            {
                "appliance": "computer",
                "data": 118.5688479513574
            }
        ],
        "production": [
            [
                {
                    "DieselGenerator": "Home"
                },
                5000.0,
                [
                    {
                        "end": 800.0,
                        "start": 15.0
                    }
                ]
            ]
        ]
    },
    "message": "Here is the detail",
    "status": "ok"
}
```
### Get consumed vs produced
#### request
_requires JWT token for access_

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