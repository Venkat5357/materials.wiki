* servlet lifecycle methods:
* init()-  invoked only once when first request comes for the servlet. It is used to initialize the servlet.
* service() - invoked at each request.The service() method is used to service the request.
* destroy() - invoked only once when servlet is unloaded.

* difference between GenericServlet and HttpServlet?
* GenericServlet is protocol independent whereas HttpServlet is HTTP protocol specific. HttpServlet provides additional functionalities such as state management etc.

* ServletConfig and ServletContext:
* ServletConfig is a unique object per servlet whereas ServletContext is a unique object for complete application.
* ServletConfig is used to provide init parameters to the servlet whereas ServletContext is used to provide application level init parameters that all other servlets can use.
* We can’t set attributes in ServletConfig object whereas we can set attributes in ServletContext that other servlets can use in their implementation.

RequestDispatcher:
* interface is used to forward the request to another resource that can be HTML, JSP or another servlet in same application.
* also use this to include the content of another resource to the response.
* used for inter-servlet communication in the same context.
There are two methods defined in this interface:

void forward(ServletRequest request, ServletResponse response) – forwards the request from a servlet to another resource (servlet, JSP file, or HTML file) on the server.
void include(ServletRequest request, ServletResponse response) – includes the content of a resource (servlet, JSP page, HTML file) in the response.
We can get RequestDispatcher in a servlet using ServletContext getRequestDispatcher(String path) method.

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
