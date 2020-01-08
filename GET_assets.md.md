# API Endpoint

    GET /assets
    
Returns all assets.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

Nona

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/assets

### Response
``` json
[
    {
        "_id": "5e16314d7f11be19944b4614",
        "tagging_number": "SampleTagNo1",
        "serial_number": "SN0123",
        "product": "DESKTOP PC 1",
        "brand": "DELL",
        "date_received": "2019-10-14T22:36:21.119Z",
        "assigned_to": {
            "shift": [
                "MID"
            ],
            "type": [
                "User"
            ],
            "status": [
                "Enabled"
            ],
            "_id": "5da4f8653c112c4620da6b62",
            "first_name": "juander",
            "last_name": "pedro",
            "job_role": "Illustrator Artist",
            "department": "Graphics",
            "email": "test",
            "created_date": "2019-10-14T22:36:21.119Z",
            "profilePhoto": "uploads/12cf34a9ff0863fd59eb2ede016fd201e198d315484c031abaa1ab6875afbef2.png"
        },
        "ip_address": "192.168.0.1",
        "comodo": true,
        "created_date": "2020-01-08T19:45:17.018Z"
    },
    {
        "_id": "5e1633367f11be19944b4615",
        "tagging_number": "SampleTagNo2",
        "serial_number": "SN0122",
        "product": "DESKTOP PC 2",
        "brand": "HP",
        "date_received": "2019-12-22T22:36:21.119Z",
        "assigned_to": {
            "shift": [
                "MID"
            ],
            "type": [
                "User"
            ],
            "status": [
                "Enabled"
            ],
            "_id": "5da4f8653c112c4620da6b62",
            "first_name": "juander",
            "last_name": "pedro",
            "job_role": "Illustrator Artist",
            "department": "Graphics",
            "email": "test",
            "created_date": "2019-10-14T22:36:21.119Z",
            "profilePhoto": "uploads/12cf34a9ff0863fd59eb2ede016fd201e198d315484c031abaa1ab6875afbef2.png"
        },
        "ip_address": "192.168.0.2",
        "comodo": false,
        "created_date": "2020-01-08T19:53:26.633Z"
    }
]
```
