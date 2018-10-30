Proposal, subject to change

## User app endpoints (port 3001):

|Verb|Endpoint|Auth?|JSON Body|Response|Description|
|----|--------|-----|----|--------|-----------|
|POST|/user/register|No|`{ "user": { "username", "password", "email" }}`|[User](#user)|New user|
|POST|/user/login|No|`{ "user": { "username", "password" }}`|[User](#user)|Existing user|
|POST|/device/register|Yes||[Access Code](#access-code)|Generates short-lived access code to tie device to user|
|GET|/device|Yes||[Device list](#device-list)|Devices belonging to user|
|GET|/device/`<id>`|Yes||[Device](#device)|Get device details|
|PATCH|/device/`<id>`|Yes||[Device](#device)|Update device details|
|DELETE|/device/`<id>`|Yes||`200(OK)` status|Deletes device for user|
|GET|/device/`<id>`/location|Yes||[Location list](#location-list)|Locations for Device|
|GET|/device/`<id>`/location?start=`<startTime>`&end=`<endTime>`|Yes||[Location list](#location-list)|Locations or Device during given time period|

## Device endpoints (port 3002):

|Verb|Endpoint|Auth?|JSON Body|Response|Description|
|----|--------|-----|----|--------|-----------|
|POST|/location|Yes|`{ "location": { "time", "latitude", "longitude" }}`|`200(OK)` status|Stores GPS location data|
|POST|/register|No|`{ "device": { "accessCode", "macAddress" }}`|[Token](#token)|Add device to user tied to access code|

Use normal REST server to start. Then attempt to use CoAP for this, since it also uses REST it should refactor nicely.

## Authentication Header
For routes requiring authentication, use the following header:

```
Authorization: Bearer <token>
```

## JSON Responses

Objects returned by API. Check out http://jsonapi.org/format/ for standards on JSON responses

### Token
```JSON
{
    "token": "xxx.yyy.zzz"
}
```

### Access Code
```JSON
{
    "accessCode": "xxx-yyy-zzz"
}
```

### User
```JSON
{
    "user": {
        "username": "TestUser",
        "email": "user@test.ca",
        "createdAt": "2018-04-22 08:07:24",
        "updatedAt": "2018-04-22 08:07:24",
        "token": "xxx.yyy.zzz"
    }
}
```

### Device
```JSON
{
    "device": {
        "id": 16,
        "name": "Vehicle 1",
        "type": "Car",
        "brand": "Honda"
        "model": "Civic"
        "createdAt": "2018-04-22 08:07:24",
        "updatedAt": "2018-04-22 08:07:24"
    }
}
```

### Device list
```JSON
{
    "devices": [
        {
            "id": 16,
            "name": "Vehicle 1",
            "type": "Car",
            "brand": "Honda",
            "model": "Civic",
            "createdAt": "2018-04-22 08:07:24",
            "updatedAt": "2018-04-22 08:07:24"
        },
        {
            "id": 34,
            "name": "Vehicle 2",
            "type": "Car",
            "brand": "Ford",
            "model": "Mustang",
            "createdAt": "2018-04-22 08:07:24",
            "updatedAt": "2018-04-22 08:07:24"
        }
    ]
}
```

### Location list
```JSON
{
    "locations": [
        {
            "timestamp": "2019-01-01 00:00:01.000000",
            "latitude": "42.774955,18.955061",
            "longitude": "154.325495,20.238661"
        },
        {
            "timestamp": "2019-01-01 00:00:02.000000",
            "latitude": "42.784900,18.957068",
            "longitude": "154.325660,20.238660"
        }
    ]
}
```

### Errors and Status Codes

Form of JSON response:
```JSON
{
  "error": {
    "message": "<error message>"
  }
}
```

**Error status codes:**

| Status Code   | Meaning                                                       |
| ------------- | ------------------------------------------------------------- |
| 401           | Unauthorized - Requires authentication                        |
| 403           | Forbidden - User doesn't have permission                      |
| 404           | Not found - server can't find resource. Usually bad api call. |
| 422           | Validation error - problem with request body                  |