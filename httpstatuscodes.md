
https://restfulapi.net/http-status-codes/

Idempotent:
*  method is said to be idempotent if it returns the same result every time(GET,PUT,DELETE,HEAD, and OPTIONS) are idempotent where as POST is  non-idempotent.

GET VS POST:
* Get is idempotent also called safe method where as post is non- idempotent.
* using GET you can send limited data in the header request URL.
* GET method is not secure because data is exposed in the URL and we can easily bookmark it and send similar request again, POST is secure because data is sent in request body and we can’t bookmark it.
* GET is the default HTTP method whereas we need to specify method as POST to send request with POST method.
* Hyperlinks in a page uses GET method.

MIME Type: - 
* Content-Type” response header is known as MIME Type. Server sends MIME type to client to let them know the kind of data it’s sending.(ex: text/html,application/xml,application/json.


HTTP Status Codes:

1xx - informational

2xx - success

200 OK
201 Created
202 Accepted
204 No Content

3xx - redirection

4xx - client error

5xx - server error

 "Top 10" HTTP Status Code. More REST service-specific information is contained in the entry.



 400 Bad Request - The request could not be understood by the server due to malformed syntax. The client SHOULD NOT repeat the request without modifications.

 401 Unauthorized
The request requires user authentication

403 Forbidden
The server understood the request, but is refusing to fulfill it. 

 404 Not Found
The server has not found anything matching the Request-URI.

409 Conflict
The request could not be completed due to a conflict with the current state of the resource.

500 Internal Server Error - The server encountered an unexpected condition which prevented it from fulfilling the request.

503 Service Unavailable
The server is currently unable to handle the request due to a temporary overloading or maintenance of the server. 