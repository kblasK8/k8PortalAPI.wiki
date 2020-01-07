# API Endpoint

    POST /wiki
    
Create a wiki.

## Header
Key | Value
--- | ---
Authorization | Bearer \<token\>
Content-Type | multipart/form-data

## Parameters
Field | Data Type | Required | Description
--- | --- | --- | ---
title | string | N | Title name
department | string | N | Department owner
author | string | N | Author or creator
contributors | string | N | Other content contributors. Object is<br /> { account_id : "value" }
type | string | N | Wiki type. Option values are ["parent", "child"].
content | string | N | Wiki contents
parentWiki | string | N | If child type, it's parent Wiki ID.
tags | string | N | Wiki tag labels

## Example
### Request URL

    http://portal.boldbusiness.com/api/v1/wiki

### Request Body
``` json
{
    "title" : "Wiki test",
    "author" : "5da4f6923c112c4620da6b4d",
    "contributor" : "5db73cc48b65046678cc5111",
    "type" : "parent",
    "department" : "Development",
    "content" : "Test content. This is a paragraph."
}
```

### Response
``` json
{
    "tags": [],
    "images": [],
    "_id": "5e147a76ba5d7eb2f6b1c334",
    "title": "Wiki test",
    "author": "5da4f6923c112c4620da6b4d",
    "content": "Test content. This is a paragraph.",
    "type": "parent",
    "department": "Development",
    "contributors": [],
    "created_date": "2020-01-07T12:32:54.093Z"
}
```
