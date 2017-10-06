Dependency injection : - design pattern that impelents inversion of control for resolving dependencies from the code.a class recieves the instances of objects it needs(dependecies) from an external sources rather than creating them itself.

Inversion of Cotroll : - principle in software engineering by which control of objects is transferred to a container.

IOC container : - Responsible  to instantiate, configure and assemble the dependencies between objects.

Spring IOC cotainers: Spring provides 2 IOC containers - BeanFactory and Applcation Context

BeanFactory vs Applcation Context :

- org.springframework.beans.factory.BeanFactory: - XmlBeanFactory is the implementation class for the BeanFactory interface.



* ApplicationContext interface is built on top of the BeanFactory interface. It adds some extra functionality than BeanFactory such as simple integration with Spring's AOP, message resource handling (for I18N), event propagation, application layer specific context (e.g. WebApplicationContext) for web application. So it is better to use ApplicationContext than BeanFactory.
* ClassPathXmlApplicationContext class is the implementation class of ApplicationContext interface.

Bean Post Processors:

* allows you to add some custom logic before and after spring bean creation
* to implement bean post processor logic, we need to create a class which implements BeanPostProcessor interface and override 2 methods(postProcessAfterInitialization and postProcessorBeforeInitialization).


@Component – Indicates a auto scan component.  
@Repository – Indicates DAO component in the persistence layer. Automatic exception translation in your persistence layer.which will act as database repository
@Service – Indicates a Service component in the business layer.   
@Controller – Indicates a controller component in the presentation layer.

Circular Dependency

When A -> B -> A, A is dependent on B and vice-versa. Spring’s IOC container will detect such circular dependencies at runtime and throws ObjectCurrentlyInCreationException. This is more prevalent in the case of constructor injection.