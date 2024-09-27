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
    "user_count": 0.0,
    "transmission_line_voltage": 0.0
}
```
### Get Grid Informataion
#### request
POST https://grid.amplify.org.za/info
Content-Type: application/json  
```json
{}
```
#### response
```json
{
    "circuits": [
        {
            "id": 0,
            "loads": [
                {
                    "load_type": {
                        "Consumer": {
                            "id": 0,
                            "resistance": 0.0,
                            "voltage": {
                                "voltage": [
                                    0.0,
                                    0.0,
                                    0.0
                                ],
                                "oscilloscope_detail": {
                                    "frequency": 0.0,
                                    "amplitude": 0.0,
                                    "phase": 0.0
                                }
                            },
                            "location": {
                                "latitude": 0.0,
                                "longitude": 0.0
                            }
                        }
                    },
                    "id": 0
                },
                {
                    "load_type": {
                        "TransmissionLine": {
                            "id": 0,
                            "resistance": 0.0,
                            "voltage": {
                                "voltage": [
                                    0.0,
                                    0.0,
                                    0.0
                                ],
                                "oscilloscope_detail": {
                                    "frequency": 0.0,
                                    "amplitude": 0.0,
                                    "phase": 0.0
                                }
                            },
                            "length": 0.0,
                            "inductance_per_meter": 0.0,
                            "location": {
                                "latitude": 0.0,
                                "longitude" :0.0
                            }
                        }
                    },
                    "id": 1
                },
                {
                    "load_type": {
                        "TransmissionLine": {
                            "id": 0,
                            "resistance": 0.0,
                            "voltage": {
                                "voltage": [
                                    0.0,
                                    0.0,
                                    0.0
                                ],
                                "oscilloscope_detail": {
                                    "frequency": 0.0,
                                    "amplitude": 0.0,
                                    "phase": 0.0
                                }
                            },
                            "length": 0.0,
                            "inductance_per_meter": 0.0,
                            "location": {
                                "latitude": 0.0,
                                "longitude": 0.0
                            }
                        }
                    },
                    "id": 2
                },
            ],
            "connections": [
                {
                    "Parallel": [
                        0,
                        1
                    ]
                },
                {
                    "Series": [
                        0,
                        2
                    ]
                },
             ],
            "generators": [
                {
                    "id": 0,
                    "voltage": {
                        "voltage": [
                            0.0,
                            0.0,
                            0.0
                        ],
                        "oscilloscope_detail": {
                            "frequency": 0.0,
                            "amplitude": 0.0,
                            "phase": 0.0
                        }
                    },
                    "max_voltage": 0.0,
                    "frequency": 0.0,
                    "transmission_line": 0,
                    "location": {
                        "latitude": 0.0,
                        "longitude": 0.0
                    }
                },
            ],
            "transformers": []
        }
    ],
    "frequency": 50.0,
    "started": true
}
```
### Set consumer use
#### request
POST https://grid.amplify.org.za/set_consumer  
Content-Type: application/json  
```json
{
  "circuit": <circuit id for circuit on which consumer is>,
  "consumer": <consumer id of consumer>,
  "power": <watt value to set consumer to>
}
```
#### response
```json
{
    "message": "succesfully set",
    "status": "ok"
}
```
### Set generator generation
#### request
POST https://grid.amplify.org.za/set_generator 
Content-Type: application/json  
```json
{
  "circuit": <circuit id for circuit on which generator is>,
  "generator": <generator id of generator>,
  "power": <watt value to set generator to>
}
```
#### response
```json
{
    "message": "succesfully set",
    "status": "ok"
}
```
### Add new generator
#### request
POST https://grid.amplify.org.za/add_generator 
Content-Type: application/json  
```json
{
    "latitude" : 0.0,
    "longitude" : 0.0
}
```
#### response
```json
{
    "circuit": 0,
    "generator": 0
}
```
### Add new consumer
#### request
POST https://grid.amplify.org.za/add_generator 
Content-Type: application/json  
```json
{
    "latitude" : 0.0,
    "longitude" : 0.0
}
```
#### response
```json
{
    "circuit": 0,
    "consumer": 0
}
```


















