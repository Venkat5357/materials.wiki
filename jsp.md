Implicit Objects :-
- 9 implicit objects (out,request,response,session,config,application,pageContext,page,exception)

JSP lifecycle :-
* jspInit() - can override
* _jspService() - can't override the method
* jspDestroy() - can override to 

JSP Scripting Elements: 

Scriptlet tag (<% %>):- 
* used to write javacode.
*  scriptlet tag can only declare variables not methods.
* any code written inside the scriptlet tag goes inside _jspService() method.

expression tag(<%= %>) : 
* code placed within JSP expression tag is written to the output stream of the response.

declaration tag (<%! %>):-  
*  used to create class level variables and methods.
* code written inside the jsp declaration tag is placed outside the service() method of auto generated servlet.
* can’t use implicit objects inside declaration because JSP implicit objects are local to service method and added by JSP Container while translating JSP page to servlet source code. 

JSP Directives:

pageDirective:
* directive defines attributes that apply to an entire JSP page. 
* some of the attributes are (import,contentType,extends,info,buffer,language,isELIgnored,isThreadSafe,autoFlush,session,pageEncoding,errorPage,isErrorPage)

Include Directive:(<%@ include file="resourceName" %>)
* includes contents of any resource.
* includes the original content of the included resource at page translation time (better for static files).

Jsp Include action tag(<jsp:include page="relativeURL | <%= expression %>" />  ):

* includes the resource at request time so it is better for dynamic pages.
* calls the include method. 

TagLib Directive:
* JSP taglib directive is used to define a tag library that defines many tags.

Forward():-
* used to pass the request to another resource for further processing within the same server, another resource    could be any servlet, jsp page any kind of file.
* This is also called server side redirect.
 * This method is declared in RequestDispatcher Interface.
 * Signature: forward(ServletRequest request, ServletResponse response)
 * 

sendRedirect(): - 
* used to redirect client request to some other location for further processing ,the new location is available on different server or different context.
* also called as client side redirect.
* This method is declared in HttpServletResponse.

Exception Handling in JSP?
* By using page directive errorPage and isErrorPage attributes.
* By <error-page> element in web.xml file.

* place our JSP pages in WEB-INF directory to avoid direct access to JSP page from client browser. 

* prevent implicit session creation in JSP - use <%@ page session="false" %>