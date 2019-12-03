# Account

    POST /accounts
    
Create a user account.

## Header
| KEY  | VALUE |
| ------------- | ------------- |
| Content-Type | application/json |

## Parameters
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

## Example
### Request

    http://portal.boldbusiness.com/api/v1/accounts

### Response
``` json

```
