<h1> Api Documentation </h1>

<h3> Get thesis information: </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ | -------------| ----------| ---------- |
| /thesis   | GET | page:integer ,university:id,professor:id| Get all available thesis | No |
| /thesis/:_thesisId_ | GET  | | Get the specified thesis | No |
| /thesis/completed | GET  | | Get all completed thesis | No |
 
<h3> Routes for professors theses: </h3>

| URL  | METHOD | QUERY PARAMS | Description | Authorization |
| ------------- | ------------ |  ------------| ----------| ---------- |
| /professor/thesis | GET | page:integer | Get all theses of user(professor) | Professor Token |
| /professor/:_thesisId_ | GET  | | Get the specified thesis of user(professor) | Professor Token |
| /professor/thesis | POST  |  | Create a new Thesis | Professor Token |
| /professor/thesis/:_thesisId_ | PUT|  | Update specified thesis | Professor Token |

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
















