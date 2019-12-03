# Account

    GET /accounts
    
Returns all user accounts.

## Parameters
None

## Example
### Request

    http://portal.boldbusiness.com/api/v1/accounts

### Response
``` json
[
    {
        "shift": [
            "GY"
        ],
        "type": [
            "Admin"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5d37a2d9064343668824a0bc",
        "first_name": "ken",
        "last_name": "Blas",
        "job_role": "Angular Developer",
        "department": "Development",
        "email": "test",
        "created_date": "2019-07-24T00:14:17.021Z",
        "profilePhoto": "uploads/73eea5e3b715106854d69a5a1770573346f3757402058fc4a1f7c8d0f41d4fdf.png"
    },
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
        "_id": "5d39d027064343668824a0bd",
        "first_name": "Anj",
        "last_name": "Perez",
        "job_role": "Video Producer Lead",
        "department": "Video",
        "email": "mperez@k8appliedinnovation.ph",
        "created_date": "2019-07-25T15:52:07.514Z"
    },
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
        "_id": "5d39d0e0064343668824a0be",
        "first_name": "Ron",
        "last_name": "Rivero",
        "job_role": "Developer",
        "department": "Development",
        "email": "rrivero@k8appliedinnovation.ph",
        "created_date": "2019-07-25T15:55:12.881Z"
    },
    {
        "shift": [
            "MID"
        ],
        "type": [
            "Admin"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5d4afffac220e44d11f7e662",
        "first_name": "Marlon",
        "last_name": "Aromin",
        "job_role": "Dev Lead",
        "department": "Development",
        "email": "maromin@k8appliedinnovation.ph",
        "created_date": "2019-08-07T16:44:42.607Z"
    },
    {
        "shift": [
            "GY"
        ],
        "type": [
            "User"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5d4b02c5c220e44d11f7e663",
        "first_name": "Josh",
        "last_name": "Ocampos",
        "job_role": "Dev",
        "department": "Development",
        "email": "jocampos@k8appliedinnovation.ph",
        "created_date": "2019-08-07T16:56:37.117Z"
    },
    {
        "shift": [
            "MID"
        ],
        "type": [
            "Admin"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5d4b02f3c220e44d11f7e664",
        "first_name": "Beth",
        "last_name": "Barte",
        "job_role": "Manager",
        "department": "Development",
        "email": "bbarte@boldbusiness.com",
        "created_date": "2019-08-07T16:57:23.260Z"
    },
    {
        "shift": [
            "GY"
        ],
        "type": [
            "Admin"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5d4b034fc220e44d11f7e665",
        "first_name": "Manuel",
        "last_name": "Siocon",
        "job_role": "Lead",
        "department": "SEO",
        "email": "msiocon@boldbusiness.com",
        "created_date": "2019-08-07T16:58:55.849Z"
    },
    {
        "shift": [
            "GY"
        ],
        "type": [
            "User"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5d4cc42db04b2c72f3b1a44c",
        "first_name": "Rosli",
        "last_name": "Ali",
        "job_role": "Illustrator",
        "department": "Illustrator",
        "email": "ros",
        "created_date": "2019-08-09T00:54:05.053Z"
    },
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
        "_id": "5d5177aa8a149f78dd73d39a",
        "first_name": "Mike",
        "last_name": "Robles",
        "job_role": "SEO Specialist",
        "department": "SEO",
        "email": "mrobles@k8appliedinnovation.ph",
        "created_date": "2019-08-12T14:28:58.963Z"
    },
    {
        "shift": [
            "GY"
        ],
        "type": [
            "User"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5d665e680ca0e7703176ee74",
        "first_name": "John Lloyd",
        "last_name": "Morilla",
        "job_role": "QA",
        "department": "Quality Assurance",
        "email": "jmorilla@k8appliedinnovation.ph",
        "created_date": "2019-08-28T10:58:48.545Z"
    },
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
        "_id": "5d722e9d0ca0e7703176ee75",
        "first_name": "Viktor",
        "last_name": "Toledo",
        "job_role": "Script Writer",
        "department": "Video",
        "email": "vtoledo@k8appliedinnovation.ph",
        "created_date": "2019-09-06T10:02:05.663Z"
    },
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
        "_id": "5d7678a30ca0e7703176ee76",
        "first_name": "Joy",
        "last_name": "Clarin",
        "job_role": "Web Dev",
        "department": "Development",
        "email": "jclarin@k8appliedinnovation.ph",
        "created_date": "2019-09-09T16:06:59.253Z"
    },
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
        "_id": "5d77bf2a0ca0e7703176ee78",
        "first_name": "Lore",
        "last_name": "Perez",
        "job_role": "SR QA Engineer",
        "department": "Quality Assurance",
        "email": "lperez@k8appliedinnovation.ph",
        "created_date": "2019-09-10T15:20:10.816Z"
    },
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
        "_id": "5d790fad0ca0e7703176ee83",
        "first_name": "Christine",
        "last_name": "Sese",
        "job_role": "Web Dev",
        "department": "Development",
        "email": "csese@k8appliedinnovation.ph",
        "created_date": "2019-09-11T15:15:57.914Z"
    },
    {
        "shift": [
            "GY"
        ],
        "type": [
            "User"
        ],
        "status": [
            "Enabled"
        ],
        "_id": "5dd7d3c4a7dcfa5f28aaaebc",
        "first_name": "Melvin",
        "last_name": "Clomata",
        "job_role": "Business Excellence",
        "department": "Development",
        "email": " mclomata@k8appliedinnovation.ph",
        "created_date": "2019-11-22T12:25:40.258Z"
    }
]
```
