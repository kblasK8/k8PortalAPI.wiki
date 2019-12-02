# K8Portal REST API v1

## Overview

K8Portal is a REST API that receives and sends data to manage K8 Applied Innovation's employee transactions in the web portal. The K8Portal API provides functionality to different modules and able to use in different platforms. The design of the API applies the JSON web token authorization for security purposes.

## Tech stack
- MongoDB - a NoSQL Database
- Angular 8 - frontend framework for web portal
- ExpressJS - NodeJS framework used for routing, receiving and sending data
- NodeJS - Runtime backend server for javascript
- NGINX - HTTP server to serve a proxy server for NodeJS and serve the frontend web pages
- PM2 - Daemon process manager for NodeJS
- NPM - Node Package Manager

## API Versioning
The first part of the URI path specifies the API version you wish to access in the format `v{version_number}`. 
For example, version 1 of the API (most current) is accessible via:
```no-highlight
http://portal.boldbusiness.com/api/v1/
```