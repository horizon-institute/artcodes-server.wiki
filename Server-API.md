## OAuth

Most API calls require an OAuth token header.
TODO How to get & use

## API Calls

### GET https://aestheticodes.appspot.com/recommended


### GET https://aestheticodes.appspot.com/experiences 

Returns a json object containing information about all deployments

### GET https://aestheticodes.appspot.com/experience/_experience_id_

Returns the sensor data for a deployment. All the following parameters are optional
* format - json comma separated list of sensor ids, defaults to all sensors
* channels - comma separated list of channels, defaults to all non-hidden channels. Use 'all' to output all channels, including normally hidden channels like signal strength and battery
* simplify - set to false to return all data
* start - limits to data after start date. Formatted like 2017-01-18 16:34:56
* end - limits to data before end date. Formatted like 2017-01-18 16:34:56

**Example response**
```json
{
    "sensors": [{
        "id": 7,
        "name": "Electricity 1",
        "location": "Electricity 1",
        "channels": [{
            "id": "ELEC",
            "name": "Electricity",
            "units": "W",
            "data": [
                {"time": 1489074517920, "value": 20.000279285077713},
                {"time": 1489400836395, "value": 19.999943017821185}
            ]
        }]
    }],
    "annotations": [{
        "id": 1,
        "text": "Test",
        "start": "2017-03-10 23:06:23",
        "end": "2017-03-11 19:18:50",
        "layer": 1,
        "author": "admin",
        "deployment": 1,
        "created": "2017-03-13 10:41:54"
    }]
}
```

### DELETE https://aestheticodes.appspot.com/experience/_experience_id_

### PUT https://aestheticodes.appspot.com/experience/_experience_id_

### POST https://aestheticodes.appspot.com/experience

### GET https://aestheticodes.appspot.com/search

### POST https://aestheticodes.appspot.com/interaction 



### GET /api/hub/_HUB MAC Address_/ping

Method for hub to ping the server

### POST /api/reading

Endpoint used to post new sensor readings to the server. 
Post with body formatted as form data, with the following 
* hub - mac address of a hub
* sensor - id of a sensor
* channel - id of a channel, eg. TEMP
* value - sensor value