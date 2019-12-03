# K8Portal REST API v1

## Overview

K8Portal is a REST API that receives and sends data to manage K8 Applied Innovation's employee transactions in the web portal. The K8Portal API provides functionality to different modules and able to use in different platforms. The design of the API applies the JSON web token authorization for security purposes.

## Tech stack
- ExpressJS - NodeJS framework used for routing, receiving and sending data
- MongoDB - a NoSQL Database
- NGINX - HTTP web server to serve a proxy for NodeJS and render the frontend web pages.
- NodeJS - Runtime backend server for javascript
- NPM - Node Package Manager
- PM2 - Daemon process manager for NodeJS

## API Versioning
The first part of the URI path specifies the API version you wish to access in the format `v{version_number}`. 
For example, version 1 of the API is accessible via:
```no-highlight
http://portal.boldbusiness.com/api/v1/
```

## Authentication
**Step 1: Requesting the Token** <br />
REST API endpoint to request a token based on the supplied user email and password. Returns a token that valid for 7 days by default.

* **URL:**

  /login

* **Method:**

  `POST`

* **Header:**

  | KEY  | VALUE |
  | ------------- | ------------- |
  | Content-Type | application/json |
  
*  **URL Params:**

   None

* **Data Params:**

  ```no-highlight
  {
     "email" : "test@k8appliedinnovations.ph",
     "password" : "password123"
  }
  ```

* **Success Response:**

  * **Code:** 200 OK
  * **Content:**
    ```no-highlight
    {
       "token" : "1yJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1ZGE0Zjg2NTNjMTEyYzQ2MjBkYTZiNjIiLCJmaXJzdF9uYW1lIjoianVhbmRlciIsImxhc3RfbmFtZSI6InBlZHJvIiwiZW1haWwiOiJ0ZXN0IiwiaWF0IjoxNTc0ODc3OTM4LCJleHAiOjE1NzU0ODI3Mzh9.IVp5FUDRPfrXCliE6IkjS_9pnhbVmIeSPOTGGQNcG52"
    }
    ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED
  * **Content:**
    ```no-highlight
    {
       "statusCode": 401,
       "error": true,
       "msg": "Invalid credentials."
    }
    ```

## Authorization

**Step 2: Providing the Token with Subsequent Requests** <br />
Supply the retrieved token from the /login endpoint and input it in the header as the authorization bearer to call to a different REST API endpoint.

Format: <br />
Authorization : Bearer \<token\>

* **Header:**

  | KEY  | VALUE |
  | ------------- | ------------- |
  | Authorization | Bearer 1yJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1ZGE0Zjg2NTNjMTEyYzQ2MjBkYTZiNjIiLCJmaXJzdF9uYW1lIjoianVhbmRlciIsImxhc3RfbmFtZSI6InBlZHJvIiwiZW1haWwiOiJ0ZXN0IiwiaWF0IjoxNTc0ODc3OTM4LCJleHAiOjE1NzU0ODI3Mzh9.IVp5FUDRPfrXCliE6IkjS_9pnhbVmIeSPOTGGQNcG52 |

* **Error Response:**
If invalid token value or no authorization header exist then the error response below are the following

  * **Code:** 403 FORBIDDEN
  * **Content:**
    ```no-highlight
    {
       "statusCode": 403,
       "error": true,
       "msg": "Forbidden. Invalid token."
    }
    ```
  or

  * **Code:** 403 FORBIDDEN
  * **Content:**
    ```no-highlight
    {
       "statusCode": 403,
       "error": true,
       "msg": "Forbidden. No authorization token."
    }
    ```

## API Endpoints
The following endpoints are the functionalities of K8Portal and subdivided by module.

### 1. Project Management
#### [Accounts]
- **[<code>GET</code> /accounts](GET_accounts.md)** - Returns all user accounts.
- **[<code>POST</code> /accounts](POST_accounts.md)** - Create a user account.
- **[<code>GET</code> /accounts/:accountId](GET_accounts_accountId.md)** - Returns a single user information.
- **[<code>POST</code> /accounts/:accountId](POST_accounts_accountId.md)** - Update user account information.
- **[<code>DELETE</code> /accounts/:accountId](DELETE_accounts_accountId.md)** - Disable user account.
- **[<code>GET</code> /accounts/department/:department](GET_accounts_department_department.md)** - Returns all user under a specific department.
- **[<code>GET</code> /accounts/type/:type](GET_accounts_type_type.md)** - Returns all user under a specific type.
- **[<code>POST</code> /accounts/search/filter](POST_accounts_search_filter.md)** - Search user based on user's attributes.

#### [Departments]
- **[<code>GET</code> /departments](GET_departments.md)** - Returns all work departments.
- **[<code>POST</code> /departments](POST_departments.md)** - Create a department.
- **[<code>GET</code> /departments/:departmentId](GET_departments_departmentId.md)** - Returns a single department information.
- **[<code>PUT</code> /departments/:departmentId](POST_departments_departmentId.md)** - Update department information.
- **[<code>DELETE</code> /departments/:departmentId](DELETE_departments_departmentId.md)** - Delete a department.

#### [Departments]
- **[<code>GET</code> /departments](GET_departments.md)** - Returns all work departments.
- **[<code>POST</code> /departments](POST_departments.md)** - Create a department.
- **[<code>GET</code> /departments/:departmentId](GET_departments_departmentId.md)** - Returns a single department information.
- **[<code>PUT</code> /departments/:departmentId](POST_departments_departmentId.md)** - Update department information.
- **[<code>DELETE</code> /departments/:departmentId](DELETE_departments_departmentId.md)** - Delete a department.

#### [IDP]
- **[<code>GET</code> /idp](GET_idp.md)** - Returns all IDPs.
- **[<code>POST</code> /idp](POST_idp.md)** - Create an IDP.
- **[<code>GET</code> /idp/:idpId](GET_idp_idpId.md)** - Returns a single IDP information.
- **[<code>PUT</code> /idp/:idpId](POST_idp_idpId.md)** - Update an IDP information.
- **[<code>DELETE</code> /idp/:idpId](DELETE_idp_idpId.md)** - Delete an IDP.
