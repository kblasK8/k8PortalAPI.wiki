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
--- | --- | --- | ---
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
profilePhoto | string | N | User account profile photo.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/accounts/5da4f8653c112c4620da6b62

### Request Body
``` json
    {
        "first_name" : "Juan",
        "middle_name" : "Dalisay",
        "last_name" : "Balagtas",
        "suffix_name" : "Jr.",
        "job_role" : "Angular Developer",
        "department" : "Development",
        "email" : "test@k8appliedinnovation.ph",
        "password" : "testpassword123",
        "shift" : "GY",
        "type" : "User"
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
    "job_role": "test",
    "department": "Video",
    "email": "test",
    "created_date": "2019-10-14T22:36:21.119Z",
    "profilePhoto": "uploads/535e6198c53e6d6f758b41118e481ee898a184a27c7d740c0375431a4493d54d.jpg"
}
```
