* servlet lifecycle methods:
* init()-  invoked only once when first request comes for the servlet. It is used to initialize the servlet.
* service() - invoked at each request.The service() method is used to service the request.
* destroy() - invoked only once when servlet is unloaded.

* difference between GenericServlet and HttpServlet?
* GenericServlet is protocol independent whereas HttpServlet is HTTP protocol specific. HttpServlet provides additional functionalities such as state management etc.

Idempotent:
*  method is said to be idempotent if it returns the same result every time(GET,PUT,DELETE,HEAD, and OPTIONS) are idempotent where as POST is  non-idempotent.

GET VS POST:
* Get is idempotent also called safe method where as post is non- idempotent.
* using GET you can send limited data in the header request URL.
* GET method is not secure because data is exposed in the URL and we can easily bookmark it and send similar request again, POST is secure because data is sent in request body and we can’t bookmark it.
* GET is the default HTTP method whereas we need to specify method as POST to send request with POST method.
* Hyperlinks in a page uses GET method.
