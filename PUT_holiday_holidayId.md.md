# API Endpoint

    PUT /holiday/:holidayId
    
Update holiday record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Description
--- | ---
:holidayId | Holiday ID

Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Holiday name
holiday_date | string | Y | Holiday date
type | string |  N | Holiday type ['Regular', 'Special non-working'].
country | string | N | Holiday country ['PH', 'US'].
year | string | N | Holiday date's year

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/holiday/5e3966c0fb7d8a8069fec944

### Request Body
``` json
{
    "name" : "X-mas day"
}
```

### Response
``` json
{
    "type": [
        "Regular"
    ],
    "country": [
        "PH"
    ],
    "_id": "5e3966c0fb7d8a8069fec944",
    "name": "X-mas day",
    "holiday_date": "2020-12-25",
    "year": "2020",
    "created_date": "2020-02-04T12:42:40.103Z",
    "updated_date": "2020-02-04T12:55:21.000Z"
}
```
