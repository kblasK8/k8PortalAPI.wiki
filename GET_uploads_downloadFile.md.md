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

    http://portal.boldbusiness.com/api/v1/uploads/12cf34a9ff0863fd59eb2ede016fd201e198d315484c031abaa1ab6875afbef2.png

### Response

    Image object render or doc file will be downloaded.
