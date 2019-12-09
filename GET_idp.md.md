# API Endpoint

    GET /idp
    
Returns all employee IDP records.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters

None

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/idp

### Response
``` json
[
    {
        "development_plans": [],
        "_id": "5db368388b65046678cc50ff",
        "name": "test2 test2",
        "userId": "5db3306e9ea66a6c0cd78e48",
        "idp_date": "2019-10-25T21:24:34.161Z",
        "job_summary": "1",
        "achievement": "1",
        "strength_soft_skills": "1",
        "strength_technical": "1",
        "development_soft_skills": "1",
        "development_technical": "1",
        "short_term": "1",
        "medium_term": "1",
        "long_term": "1",
        "date_signed_emp": "2000-12-31T16:00:00.000Z",
        "date_signed_mng": "2000-12-31T16:00:00.000Z",
        "created_date": "2019-10-25T21:25:12.002Z"
    }
]
```
