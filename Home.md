# BBPortal REST API v1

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
If invalid token value, no authorization header exist or disabled account then the error response below are the following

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
  or

  * **Code:** 401 Unauthorized
  * **Content:**
    ```no-highlight
    {
       "statusCode": 401,
       "error": true,
       "msg": "Unauthorized account."
    }
    ```

## API Endpoints
The following endpoints are the functionalities of K8Portal and subdivided by module.

### 1. Project Management
#### [Departments]
- **[<code>GET</code> /departments](GET_departments.md)** - Returns all work departments.
- **[<code>POST</code> /departments](POST_departments.md)** - Create a department.
- **[<code>GET</code> /departments/:departmentId](GET_departments_departmentId.md)** - Returns a single department information.
- **[<code>PUT</code> /departments/:departmentId](PUT_departments_departmentId.md)** - Update department information.
- **[<code>DELETE</code> /departments/:departmentId](DELETE_departments_departmentId.md)** - Delete a department.

#### [IDP]
- **[<code>GET</code> /idp](GET_idp.md)** - Returns all employee IDP records.
- **[<code>POST</code> /idp](POST_idp.md)** - Create user's IDP.
- **[<code>GET</code> /idp/:idpId](GET_idp_idpId.md)** - Return user's IDP record.
- **[<code>PUT</code> /idp/:idpId](PUT_idp_idpId.md)** - Update user's IDP.
- **[<code>DELETE</code> /idp/:idpId](DELETE_idp_idpId.md)** - Delete user's IDP record.

#### [Project]
- **[<code>GET</code> /projects](GET_projects.md)** - Returns all project list.
- **[<code>POST</code> /projects](POST_projects.md)** - Create a project.
- **[<code>GET</code> /projects/:projectId](GET_projects_projectId.md)** - Return a single project information.
- **[<code>PUT</code> /projects/:projectId](PUT_projects_projectId.md)** - Update project information.
- **[<code>DELETE</code> /projects/:projectId](DELETE_projects_projectId.md)** - Delete a project.
- **[<code>POST</code> /projectsFilter](POST_projectsFilter.md)** - Search a project.
- **[<code>GET</code> /projects/page/:pageNo/:perPage](GET_projects_page_pageNo_perPage.md)** - Returns all project list with pagination.
- **[<code>GET</code> /projects/child/:projectId](GET_projects_child_projectId.md)** - Returns all child projects of a specific project.
- **[<code>POST</code> /projects/child/:projectId](POST_projects_child_projectId.md)** - Create a child project of a specific project.
- **[<code>POST</code> /projects/boards/:projectId](POST_projects_boards_projectId.md)** - Create project board.
- **[<code>DELETE</code> /projects/boards/:projectId/:boardID](DELETE_projects_boards_projectId_boardID.md)** - Delete project board.

#### [Requirements]
- **[<code>POST</code> /requirements/viewfolder](POST_requirements_viewfolder.md)** - Show all files of a target folder.
- **[<code>POST</code> /requirements/folder](POST_requirements_folder.md)** - Create a folder.
- **[<code>DELETE</code> /requirements/folder](DELETE_requirements_folder.md)** - Delete a folder.
- **[<code>POST</code> /requirements/move](POST_requirements_move.md)** - Move files and folders.
- **[<code>POST</code> /requirements/search](POST_requirements_search.md)** - Search a file.
- **[<code>POST</code> /requirements/upload](POST_requirements_upload.md)** - Uploads a file.
- **[<code>DELETE</code> /requirements/upload](DELETE_requirements_upload.md)** - Delete a file.
- **[<code>POST</code> /requirements/download/:projectID](POST_requirements_download_projectID.md)** - Download requirements file.

#### [Resource Assignment]
- **[<code>GET</code> /ra](GET_ra.md)** - Show all resource assignment.
- **[<code>POST</code> /ra](POST_ra.md)** - Create a resource assignment.
- **[<code>GET</code> /ra/:raId](GET_ra_raID.md)** - Show data of a specific resource assignment.
- **[<code>PUT</code> /ra/:raId](PUT_ra_raID.md)** - Update a resource assignment record.
- **[<code>DELETE</code> /ra/:raId](DELETE_ra_raID.md)** - Delete a resource assignment.
- **[<code>POST</code> /raFilter](POST_raFilter.md)** - Search a resource assignment.

#### [Resource Assignment Category]
- **[<code>GET</code> /rac](GET_rac.md)** - Show all resource assignment category.
- **[<code>POST</code> /rac](POST_rac.md)** - Create a resource assignment category.
- **[<code>GET</code> /rac/:racId](GET_rac_racID.md)** - Show data of a specific resource assignment category.
- **[<code>PUT</code> /rac/:racId](PUT_rac_racID.md)** - Update a resource assignment category record.
- **[<code>DELETE</code> /rac/:racId](DELETE_rac_racID.md)** - Delete a resource assignment category.

#### [Resource Assignment Role]
- **[<code>GET</code> /rar](GET_rar.md)** - Show all resource assignment role.
- **[<code>POST</code> /rar](POST_rar.md)** - Create a resource assignment role.
- **[<code>GET</code> /rar/:rarId](GET_rar_rarID.md)** - Show data of a specific resource assignment role.
- **[<code>PUT</code> /rar/:rarId](PUT_rar_rarID.md)** - Update a resource assignment role record.
- **[<code>DELETE</code> /rar/:rarId](DELETE_rar_raID.md)** - Delete a resource assignment role.

#### [Task]
- **[<code>GET</code> /tasks](GET_tasks.md)** - Show all tasks.
- **[<code>POST</code> /tasks](POST_tasks.md)** - Create a task.
- **[<code>PUT</code> /tasks/:taskId](PUT_tasks_taskID.md)** - Update a task information.
- **[<code>DELETE</code> /tasks/:taskId](DELETE_tasks_taskID.md)** - Delete a task.
- **[<code>POST</code> /tasksFilter](POST_tasksFilter.md)** - Search a task.

#### [Uploads]
- **[<code>GET</code> /uploads/:downloadFile](GET_uploads_downloadFile.md)** - Show or download target file.

#### [Wiki]
- **[<code>GET</code> /wiki](GET_wiki.md)** - Show all wikis.
- **[<code>POST</code> /wiki](POST_wiki.md)** - Create a wiki.
- **[<code>GET</code> /wiki/:wikiId](GET_wiki_wikiId.md)** - Show specific wiki information.
- **[<code>POST</code> /wiki/:wikiId](POST_wiki_wikiId.md)** - Update wiki or upload a file in wiki.
- **[<code>DELETE</code> /wiki/:wikiId](DELETE_wiki_wikiId.md)** - Delete a wiki.
- **[<code>GET</code> /wiki/department/:deptId/:pageNo/:perPage](GET_wiki_department_deptId_pageNo_perPage.md)** - Show wikis of a department with pagination.
- **[<code>POST</code> /wikiFilter](POST_wikiFilter.md)** - Search a wiki.
- **[<code>DELETE</code> /wiki/:wikiId/:filename](DELETE_wiki_wikiId_filename.md)** - Delete file in a wiki.

### 2. Inventory Asset Management
#### [Assets]
- **[<code>GET</code> /assets](GET_assets.md)** - Returns all assets.
- **[<code>POST</code> /assets](POST_assets.md)** - Create an asset.
- **[<code>PUT</code> /assets/:assetId](PUT_assets_assetId.md)** - Update an asset.

### 3. Human Resource Information System
#### [Accounts]
- **[<code>GET</code> /accounts/me](GET_accounts_me.md)** - Returns account information based on token.
- **[<code>GET</code> /accounts](GET_accounts.md)** - Returns all user accounts.
- **[<code>POST</code> /accounts](POST_accounts.md)** - Create a user account.
- **[<code>GET</code> /accounts/:accountId](GET_accounts_accountId.md)** - Returns a single user information.
- **[<code>POST</code> /accounts/:accountId](POST_accounts_accountId.md)** - Update user account information.
- **[<code>DELETE</code> /accounts/:accountId](DELETE_accounts_accountId.md)** - Disable user account.
- **[<code>GET</code> /accounts/department/:department](GET_accounts_department_department.md)** - Returns all user under a specific department.
- **[<code>GET</code> /accounts/type/:type](GET_accounts_type_type.md)** - Returns all user under a specific type.
- **[<code>POST</code> /accounts/search/filter](POST_accounts_search_filter.md)** - Search user based on user's attributes.

#### [Holiday]
- **[<code>GET</code> /holiday](GET_holiday.md)** - Returns all holiday records.
- **[<code>POST</code> /holiday](POST_holiday.md)** - Create a holiday record.
- **[<code>GET</code> /holiday/:holidayId](GET_holiday_holidayId.md)** - Returns a single holiday record.
- **[<code>PUT</code> /holiday/:holidayId](PUT_holiday_holidayId.md)** - Update holiday record.
- **[<code>DELETE</code> /holiday/:holidayId](DELETE_holiday_holidayId.md)** - Delete holiday record.
- **[<code>POST</code> /holidayFilter](POST_holidayFilter.md)** - Search holiday based on attributes.

#### [Leave Request]
- **[<code>GET</code> /leaveRequest](GET_leaveRequest.md)** - Get all leave requests.
- **[<code>POST</code> /leaveRequest](POST_leaveRequest.md)** - Create a user leave request.
- **[<code>GET</code> /leaveRequest/:leaveRequestId](GET_leaveRequest_leaveRequestId.md)** - Returns all leave requests of a single user.
- **[<code>PUT</code> /leaveRequest/:leaveRequestId](PUT_leaveRequest_leaveRequestId.md)** - Update user's leave request.
- **[<code>DELETE</code> /leaveRequest/:leaveRequestId](DELETE_leaveRequest_leaveRequestId.md)** - Delete user's leave request.

#### [Leave Master]
- **[<code>GET</code> /leaveMaster](GET_leaveMaster.md)** - Get all leave master data.
- **[<code>POST</code> /leaveMaster](POST_leaveMaster.md)** - Create a user leave master data.
- **[<code>GET</code> /leaveMaster/:leaveMasterId](GET_leaveMaster_leaveMasterId.md)** - Returns leave master data of a single user.
- **[<code>PUT</code> /leaveMaster/:leaveMasterId](PUT_leaveMaster_leaveMasterId.md)** - Update user's leave master.

#### [Leave Type]
- **[<code>GET</code> /leaveTypes](GET_leaveTypes.md)** - Get all leave types.
- **[<code>POST</code> /leaveTypes](POST_leaveTypes.md)** - Create a leave type.
- **[<code>GET</code> /leaveTypes/:leaveTypeID](GET_leaveTypes_leaveTypeID.md)** - Returns a leave type record.
- **[<code>PUT</code> /leaveTypes/:leaveTypeID](PUT_leaveTypes_leaveTypeID.md)** - Update a leave type record.
- **[<code>DELETE</code> /leaveTypes/:leaveTypeID](DELETE_leaveTypes_leaveTypeID.md)** - Delete a leave type record.

#### [Shift]
- **[<code>GET</code> /shift](GET_shift.md)** - Get all Shifts.
- **[<code>POST</code> /shift](POST_shift.md)** - Create a shift.
- **[<code>GET</code> /shift/:shiftId](GET_shift_shiftId.md)** - Returns a shift record.
- **[<code>PUT</code> /shift/:shiftId](PUT_shift_shiftId.md)** - Update a shift record.
- **[<code>DELETE</code> /shift/:shiftId](DELETE_shift_shiftId.md)** - Delete a shift record.