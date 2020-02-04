# API Endpoint

    POST /holidayFilter
    
Search holiday based on attributes.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Data Type | Required | Description
--- | --- | --- | ---
name | string | Y | Holiday name
holiday_date | string | Y | Holiday date
type | string |  N | Holiday type ['Regular', 'Special non-working'].
country | string | N | Holiday country ['PH', 'US'].
year | string | N | Holiday date's year

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/holiday

### Request Body
``` json
{
    "type" : "Regular"
}
```

### Response
``` json
[
    {
        "type": [
            "Regular"
        ],
        "country": [
            "PH"
        ],
        "_id": "5e3820c2f10e8d120e51b06f",
        "name": "Independence day",
        "holiday_date": "2020-12-12",
        "year": "2020",
        "created_date": "2020-02-03T13:31:46.537Z"
    }
]
```
