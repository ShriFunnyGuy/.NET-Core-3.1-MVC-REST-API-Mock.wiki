Welcome to the .NET-Core-3.1-MVC-REST-API-Mock wiki!

In this project, implemented REST API using .NET Core 3.1. I employ MVC, REST, the Repository Pattern, Dependency Injection, JSON Patch to provide 6 API endpoints (Create, Read , Update and Delete resources) using Memory data.

<table>
<tr>
<td>
URI
</td>
<td>
Verb
</td>
<td>
Operation
</td>
<td>
Description
</td>
<td>
Success
</td>
<td>
Failure
</td>
</tr>

<tr>
<td>
/api/commands
</td>
<td>
GET
</td>
<td>
READ
</td>
<td>
Read all resources
</td>
<td>
200 OK
</td>
<td>
404 Not Found <br>
400 Bad Request
</td>
</tr>

<tr>
<td>
/api/commands/{id}
</td>
<td>
GET
</td>
<td>
READ
</td>
<td>
Read a single resource
</td>
<td>
200 OK
</td>
<td>
404 Not Found <br>
400 Bad Request
</td>
</tr>


<tr>
<td>
/api/commands
</td>
<td>
POST
</td>
<td>
CREATE
</td>
<td>
Create a new resource 
</td>
<td>
200 OK
</td>
<td>
404 Not Found <br>
400 Bad Request
</td>
</tr>

<tr>
<td>
/api/commands/{id}
</td>
<td>
PUT
</td>
<td>
UPDATE
</td>
<td>
Update an entire resource 
</td>
<td>
200 OK
</td>
<td>
404 Not Found <br>
400 Bad Request
</td>
</tr>

<tr>
<td>
/api/commands/{id}
</td>
<td>
PATCH
</td>
<td>
UPDATE
</td>
<td>
Update partial resource 
</td>
<td>
200 OK
</td>
<td>
404 Not Found <br>
400 Bad Request
</td>
</tr>

<tr>
<td>
/api/commands/{id}
</td>
<td>
DELETE
</td>
<td>
DELETE
</td>
<td>
Delete a single resource 
</td>
<td>
200 OK
</td>
<td>
404 Not Found <br>
400 Bad Request
</td>
</tr>
</table>
REST-API Architecture

![Architecture diagram](https://github.com/ShriFunnyGuy/.NET-Core-3.1-MVC-REST-API-Mock/blob/master/Architecture-1.jpg)

