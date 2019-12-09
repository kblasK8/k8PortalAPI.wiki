# API Endpoint

    GET /idp/:idpId
    
Return user's IDP record.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>

## Parameters
Field | Description
--- | ---
:idpId | IDP unique ID.

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/idp/5da4f6923c112c4620da6b4d

### Response
``` json
{ 
   "development_plans":[ 
      { 
         "plan":"Finish K8 Web Portal incoming modules",
         "timeline":"January 2020 - June 2020",
         "sponsor":"Managers"
      }
   ],
   "_id":"5dee897f4de2490fa7ffe5b0",
   "name":"Kenneth Blas",
   "userId":"5da4f6923c112c4620da6b4d",
   "idp_date":"2019-12-09T16:49:27.127Z",
   "job_summary":"Angular Developer",
   "achievement":"K8 web portal, Kopko website",
   "strength_soft_skills":"Presentation",
   "strength_technical":"Angular 8.\nJSON\nAJAX\nHTML,\nCSS,\nJavaScript",
   "development_soft_skills":"Sense of urgency",
   "development_technical":"NodeJS,\nREST API,\nDatabase",
   "short_term":"Finish K8 Web Portal incoming modules",
   "medium_term":"Learn NodeJS and REST API",
   "long_term":"Learn AWS Cloud computing and system architecture",
   "date_signed_emp":"2019-12-10T16:00:00.000Z",
   "date_signed_mng":"2019-12-29T16:00:00.000Z",
   "created_date":"2019-12-09T17:50:55.585Z"
}
```
