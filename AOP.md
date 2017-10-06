AOP:- breaking down progam logic into distinct parts called concerns.
Aspect: - 
 - a class that implements enterprise application concerns that cut across multiple classes - 
 - Define a class and annotate with @Aspect
 
Join Point :- 

-  join point is the specific point in the application such as method execution.
-  In Spring AOP a join points is always the execution of a method.

Advice : -

- are actions taken for a particular join point.
- they are methods that gets executed when a certain join point with matching pointcut is reached in the application.

Types of Advice : -
 - Before - run advice before method execution.
 - After - Run advice after method execution,regardless of it's outcome.
 - After-Returning - Run advice after the a method execution only if method completes successfully.
 - After- Throwing - Run advice after the a method execution only if method exits by throwing an exception.
 - Around - Run advice before and after the advised method is invoked.

Pointcut -

- expressions that matches join points to determine whether advice needs to be executed or not
- Spring framework uses the AspectJ pointcut expression language.



Spring AOP Proxy :-

-  proxy is a well-used design pattern. To put it simply, a proxy is an object that looks like another object, but adds special functionality behind the scene.
-  Spring AOP defaults to using standard JDK dynamic proxies for AOP proxies.