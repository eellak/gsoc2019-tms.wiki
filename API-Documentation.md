<h1> Api Documentation </h1>

<h2> Thesis Routes </h2>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ | -------------| ----------| ---------- |
| /thesis   | GET | page:integer ,university:id,professor:id| Get all available thesis | No |
| /thesis/:_thesisId_ | GET  | | Get the specified thesis | No |
| /thesis/completed | GET  | | Get all completed thesis | No |
| /thesis/file/:_thesisId_ | GET  | | Get files of the specified thesis | No |
| /thesis/file/:_fileId_| GET  | | Get specified file | No |



<h2> University Routes </h2>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ | -------------| ----------| ---------- |
| /university| GET | page:integer | Get all universities| No |
| /university/:_universityId_| GET | | Get specified university by Id| No |

<h2> Admin Routes </h2>

<h3> Admin for external routes </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ | -------------| ----------| ---------- |
| /admin/create_external | POST | email,password in Post body| Create external user | Admin token |
| /admin/get_externals| POST | page:integer | Get externals users | Admin token |
| /admin/get_external/:_userId_| GET | | Get specified external by id | Admin token |
| /admin/delete_external/:userId| DELETE | | Delete specified external | Admin token |
| /admin/get_not_active_externals| POST | page:integer | Get all not-active externals users | Admin token |
| /admin/activate_external/:_userId_| POST | | Activate external with the specified Id| Admin token |

<h3> Admin for user routes </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ | -------------| ----------| ---------- |
| /admin/get_users| GET| page:integer | Get all users | Admin token |
| /admin/get_user/:_userId_| GET | | Get specified user by Id| Admin token |
| /admin/delete_user/:_userId_ | DELETE || Delete specified user| Admin token |

<h3> Admin for university routes </h3>


| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ | -------------| ----------| ---------- |
| /admin/create_university| POST | _name_ of university in Post body  | Create university | Admin token |
| /admin/delete_university/:_universityId_ | DELETE | | Delete specified university | Admin token |
| /admin/application_period | POST |_application_period_start_ and _application_period_end in Post body| Specify the application period | Admin token |

 
<h2> Professor Routes </h2>

<h3> Routes for professors theses: </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------- |
| /professor/thesis | GET | page:integer | Get all theses of user(professor) | Professor Token |
| /professor/:_thesisId_ | GET  | | Get the specified thesis of user(professor) | Professor Token |
| /professor/thesis | POST  |  | Create a new Thesis | Professor Token |
| /professor/thesis/:_thesisId_ | PUT|  | Update specified thesis | Professor Token |
| /professor/thesis/:_thesisId_ | DELETE | Delete specified thesis | Professor Token

<h3> Routes for requests: </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------- |
| /professor/request| GET  | | Get all requests of user(professor) | Professor Token |
| /professor/:_requestId_| GET  | | Get the specified request | Professor Token |
| /professor/request/:_requestId_| POST| | Accept the specified request | Professor Token |
| /professor/request/:_requestId_| DELETE  | | Delete the specified request | Professor Token |
| /professor/assigned| GET  | | Get all assigned theses of professor to students | Professor Token |
| /professor/assigned/:_assignedId_ | GET  | | Get the specified thesis of professor to student | Professor Token |
| /professor/pending| GET  | | Get all pending thesis from externals or students in the university of user(professor) | Professor Token |
| /professor/pending/:_pendingId_| GET  | | Get the specified thesis from externals or students in the university of user(professor)| Professor Token |
| /professor/pending/:_pendingId_| POST  | | Accept the specified pending thesis| Professor Token |
| /professor/university| GET  | | Get all professors from the same university | Professor Token |


<h3> Routes for professor to be supervisor: </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------- |
| /professor/supervise_pending| GET  | | Get all requests for supervision from other professors to user | Professor Token|
| /professor/supervise_pending/:_supervise_requestId_| GET  | | Get the specified request for supervision from other professors to user | Professor Token|
| /professor/supervise_pending/:_supervise_requestId_| POST  | | Accept the specified request for supervision | Professor Token|

<h3> Routes for professor to propose another supervisor: </h3>
 
| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------------- |
| /professor/propose_supervisor/:_supervisorId_/:_thesisId_| POST| | Propose the specified professor to supervise the specified thesis | Professor Token|
| /professor/accept_supervisor| GET| | Get the accepted supervision requests from professors  | Professor Token|
| /professor/accept_supervisor/:_supervise_requestId_/| GET| | Get the specified accepted supervision request from professors  | Professor Token|
| /professor/accept_supervisor/:_supervise_requestId_/| POST| | Confirm the supervision request.  | Professor Token|

<h3> Routes for professor to get drafts of students in assigned thesis: </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------------- |
| /professor/draft/:_assigned_thesisId_ | GET | Get drafts names of specified assigned thesis | Professor Token |
| /professor/draft/:_assigned_thesisId_/:_draftId_ | GET | Get specified draft data of specified assigned thesis | Professor Token |

<h2> Student Routes </h2>


| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------------- |
| /student/check/:_thesisId_ | GET | Check if student has applied in a specified thesis. | Student Token |
| /student/check_assigned | GET | Check if student has assigned to a thesis. | Student Token

<h3> Student requests </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------------- |
| /student/request | GET | Get all requests of user(student) | Student Token |
| /student/request/:_thesisId_ | POST| Apply for the specified thesis | Student Token |
| /student/request:_requestId_ | Delete | Delete specified request | Student Token
| /student/request/accepted | GET | Get all accepted requests from professors | Student Token |
| /student/request/:_requestId_/accepted | GET | Get specified accepted request from professors | Student Token |
| /student/request/:_requestId_/accepted | GET | Confirm request, the specified thesis of professor is assigned to the student. All other requests of user(student) are deleted | Student Token |

<h3> Student propose thesis (pending) </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------------- |
| /student/pending | GET | Get all pending theses of user(student) | Student Token |
| /student/pending/:_thesisId_ | GET | Get specified pending thesis of user(student) | Student Token |
| /student/pending | POST | Create a thesis. It remains pending until a professor accept the thesis and student confirms the request | Student Token |
| /student/pending/:_thesisId_ | DELETE | Delete specified pending thesis of user(student) | Student Token |
| /student/pending/accepted | GET | Get all accepted pending thesis of user(student) | Student Token |
| /student/pending/:_pendingId_/accepted | GET | Get accepted specified pending thesis of user(student) | Student Token |
| /student/pending/:_pendingId_/accepted | POST | Confirm the accepted pending thesis from professor. Now thesis is currently available for assigning to a student   | Student Token |

<h3> Student Assigned Thesis </h3>

| URL  | METHOD | Description | Authorization |
| ------------- |  ------------| ----------| ---------------- |
| /student/thesis| GET | Get the assigned thesis of user(student) | Student Token |
| /student/draft/:_assigned_thesisId_| GET | Get the drafts name (no data) of the assigned thesis | Student Token |
| /student/draft/:_assigned_thesisId_/:_draftId_| GET | Get the specified draft data of the assigned thesis | Student Token |
| /student/draft/:_assigned_thesisId_| POST | Create a draft for the specified thesis| Student Token |

<h2> External Routes </h2>


| URL  | METHOD | Description | Authorization |
| ------------- | ------------ |  ----------| ---------------- |
| /external/signup| POST | Register External user. In request body there should be an email and password| |
| /external/login| POST | Login External user. In request body there should be an email and password. A jwt token is send to client | |
| /external/pending| GET| Get all theses of user(external) | External Token |
| /external/pending/:_pendingId_| GET| Get specified pending thesis of user(external) | External Token |
| /external/pending| POST | Create pending thesis. | External Token |
| /external/pending/accepted| GET| Get all accepted pending theses of user(external) | External Token |
| /external/pending/:_pendingId_/accepted| GET| Get specified accepted pending thesis of user(external) | External Token |
| /external/pending/:_pendingId_/accepted| POST | Confirm the accepted pending thesis from professor. Now thesis is currently available for assigning to a student   | External Token |
| /external/thesis/file/:_thesisId_ | POST | Post pdf file of specified pending thesis  | External Token |
| /external/thesis/_thesisId_ | PUT | Edit specified thesis | External Token |
| /external/file/:_thesisId_/:_fileId_ | DELETE| Delete specified pdf file of thesis  | External Token |


















