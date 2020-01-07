# API Endpoint

    DELETE /wiki/:wikiId
    
Delete a wiki.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:wikiId | Wiki ID

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/wiki/5e147a76ba5d7eb2f6b1c334

### Response
``` json
{
    "message": "Wiki successfully deleted."
}
```
