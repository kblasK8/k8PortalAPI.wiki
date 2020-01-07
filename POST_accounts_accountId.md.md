# API Endpoint

    POST /accounts/:id
    
Update user account information.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | multipart/form-data

## Parameters

Field | Description
--- | ---
:id | User unique ID.

Field | Data Type | Required | Description
--- | --- | --- | ---
first_name | string | Y | First name
middle_name | string | N | Middle name
last_name | string |  Y | Last name
suffix_name | string | N | Suffix name (Sr., Jr., I, II, etc)
job_role | string | N | Work job role
department | string | N | Work department
email | string | Y | Email account which also used for login.
password | string | Y | User's password. Alphanumeric and minimum of 8 characters.
shift | string | N | Work shift ['GY', 'MID'].
type | string | N | User type ['Admin', 'HR', 'Team Lead', 'Manager', 'User'].
status | string | N | User account status ['Enabled', 'Disabled']. Default is 'Enabled'.
file | binary | N | User account profile photo. Single image file upload only.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/accounts/5da4f8653c112c4620da6b62

### Request Body
``` json
{
    "job_role" : "Illustrator Artist",
    "department" : "Graphics",
    "shift" : "MID",
    "file" : \<Binary file\>
}
```

### Response
``` json
{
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
}
```
