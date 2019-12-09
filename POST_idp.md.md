# API Endpoint

    POST /idp
    
Create user's IDP.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | application/json

## Parameters
Field | Data Type | Required | Description
--- | --- | --- | ---
userId | string | Y | User unique ID
name | string | N | IDP Title name
idp_date | date |  Y | IDP filled up date
job_summary | string | Y | User's job summary description
achievement | string | Y | User's accomplishments, improvements and projects done last 6 months to 1 year.  
strength_soft_skills | string | Y | User's strength soft skills list.
strength_technical | string | Y | User's strength technical skills list.
development_soft_skills | string | Y | User's soft skills that needs to be developed.
development_technical | string | Y | User's technicacl skills that needs to be developed.
short_term | string | Y | User's short term plan within 1-2 years.
medium_term | string | Y | User's mid term plan within 3-5 years.
long_term | string | Y | User's long term plan within 5 and Up years.
date_signed_emp | string | Y | User signed date.
date_signed_mng | string | Y | Manager approval signed date.
development_plans | array | N | User's developemtn plans. The object in this array should be:<br> { "plan" : "value", "timeline" : "value", "sponsor" : "value" }

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/idp

### Request Body
``` json
{ 
   "name":"Kenneth Blas",
   "userId":"5da4f6923c112c4620da6b4d",
   "idp_date":"2019-12-09T16:49:27.127Z",
   "job_summary":"Frontend Developer",
   "achievement":"K8 web portal",
   "strength_soft_skills":"Presentation",
   "strength_technical":"Angular 8.\nJSON\nAJAX\nHTML,\nCSS,\nJavaScript",
   "development_soft_skills":"Sense of urgency",
   "development_technical":"NodeJS,\nREST API,\nDatabase",
   "short_term":"Finish K8 Web Portal incoming modules",
   "medium_term":"Learn NodeJS and REST API",
   "long_term":"Learn AWS Cloud computing and system architecture",
   "date_signed_emp":"2019-12-09T16:00:00.000Z",
   "date_signed_mng":"2019-12-09T16:00:00.000Z",
   "development_plans":[ 
      { 
         "plan":"Finish K8 Web Portal incoming modules",
         "timeline":"January 2020 - June 2020",
         "sponsor":"Managers"
      },
      { 
         "plan":"Learn NodeJS and REST API",
         "timeline":"September 2020 - June 2023",
         "sponsor":"Senior Developers"
      }
   ]
}
```

### Response
``` json
{ 
   "development_plans":[ 
      { 
         "plan":"Finish K8 Web Portal incoming modules",
         "timeline":"January 2020 - June 2020",
         "sponsor":"Managers"
      },
      { 
         "plan":"Learn NodeJS and REST API",
         "timeline":"September 2020 - June 2023",
         "sponsor":"Senior Developers"
      }
   ],
   "_id":"5dee897f4de2490fa7ffe5b0",
   "name":"Kenneth Blas",
   "userId":"5da4f6923c112c4620da6b4d",
   "idp_date":"2019-12-09T16:49:27.127Z",
   "job_summary":"Frontend Developer",
   "achievement":"K8 web portal",
   "strength_soft_skills":"Presentation",
   "strength_technical":"Angular 8.\nJSON\nAJAX\nHTML,\nCSS,\nJavaScript",
   "development_soft_skills":"Sense of urgency",
   "development_technical":"NodeJS,\nREST API,\nDatabase",
   "short_term":"Finish K8 Web Portal incoming modules",
   "medium_term":"Learn NodeJS and REST API",
   "long_term":"Learn AWS Cloud computing and system architecture",
   "date_signed_emp":"2019-12-09T16:00:00.000Z",
   "date_signed_mng":"2019-12-09T16:00:00.000Z",
   "created_date":"2019-12-09T17:50:55.585Z"
}
```
