# API Endpoint

    GET /uploads/:downloadFile
    
Show or download target file.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:downloadFile | Filename with extension.


## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/accounts/5da4f8653c112c4620da6b62

### Response

    Image object or file will be downloaded.
