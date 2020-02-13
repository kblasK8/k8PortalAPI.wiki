# API Endpoint

    DELETE /shift/:shiftId
    
Delete a shift record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:shiftId | Shift ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/shift/5e45484e31f9090fdac45532

### Response
``` json
{
    "message": "Shift successfully deleted."
}
```
