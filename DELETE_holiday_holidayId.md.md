# API Endpoint

    DELETE /holiday/:holidayId
    
Delete holiday record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:holidayId | Holiday ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/holiday/5e3966c0fb7d8a8069fec944

### Response
``` json
{
    "message": "Holiday successfully deleted."
}
```
