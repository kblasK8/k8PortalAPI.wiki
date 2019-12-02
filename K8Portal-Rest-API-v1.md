# K8Portal REST API v1

## Overview

K8Portal is a REST API that receives and sends data to manage K8 Applied Innovation's employee transactions in the web portal. The K8Portal API provides functionality to different modules and able to use in different platforms. The design of the API applies the JSON web token authorization for security purposes.

## Tech stack
- ExpressJS - NodeJS framework used for routing, receiving and sending data
- MongoDB - a NoSQL Database
- NGINX - HTTP server to serve a proxy server for NodeJS and serve the frontend web pages
- NodeJS - Runtime backend server for javascript
- NPM - Node Package Manager
- PM2 - Daemon process manager for NodeJS

## API Versioning
The first part of the URI path specifies the API version you wish to access in the format `v{version_number}`. 
For example, version 1 of the API (most current) is accessible via:
```no-highlight
http://portal.boldbusiness.com/api/v1/
```

## Authentication
**Step 1: Requesting the Token**
REST API endpoint to request a token based on the supplied user email and password. Returns a token that valid for 7 days by default.

* **URL**

  /login

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  ```no-highlight
  {
     "email" : "test@k8appliedinnovations.ph",
     "password" : "password123"
  }
  ```

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    ```no-highlight
    {
       "token" : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1ZGE0Zjg2NTNjMTEyYzQ2MjBkYTZiNjIiLCJmaXJzdF9uYW1lIjoianVhbmRlciIsImxhc3RfbmFtZSI6InBlZHJvIiwiZW1haWwiOiJ0ZXN0IiwiaWF0IjoxNTc0ODc3OTM4LCJleHAiOjE1NzU0ODI3Mzh9.IVp5FUDRPfrXCliE6IkjS_9pnhbVmIeSPOTGGQNcG58"
    }
    ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`
