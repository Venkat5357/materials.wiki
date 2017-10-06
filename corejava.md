* [Cloning](https://github.com/Venkat5357/materials/wiki/cloning)
* [Collections](https://github.com/Venkat5357/materials/wiki/collections)

Method overloading : - more than one method with same name but different arguments in same class is called method overloading.
Method Overriding : - when we have two methods with same signature,one in parent class and another in child class.

final : - keyword used with class  to make sure no other class can extend it,use in methods to make sure subclasses can't override it,used with variables to make sure once assigned value cannot be changed.

finally - block is used with try-catch to put the code that you want to get executed always, even if any exception is thrown by the try-catch block.

finalize() - method in Object class than can override in our classes.method get's called by garbage collector when the object is getting garbage collected.used to release system resources.

try-with-resources in java - feature of Java-7 for automatic resource management.before java 7 we explictily close the resource in finally block.

abstract class vs interface:
* abstract class can have method implementations whereas interface you just define method definition.
* A class can extend only one abstract class but it can implement multiple interfaces.
* Interfaces are used to define contract for the subclasses whereas abstract class  define contract but also provide other methods implementations for subclasses to use.
* Abstract classes methods can have access modifiers as public, private, protected, static but interface methods are implicitly public and abstract.

Marker Interface:- 
* it's an empty interface without any method but used to force some functionality in implementing classes by Java. Serializable and Cloneable are some ex.

Wrapper classes: - 
* wrapper classes are the Object representation of eight primitive types in java.wrapper classes in java are immutable and final.

Autoboxing and unBoxing:- 
* Converting primitive type to object is called autoboxing where as object to primitive is called unboxing.

Java Reflection:- 
* provides ability to inspect and modify the runtime behaviour of java application.We can inspect a java class, interface, enum and get their methods and field details.
* Spring,Hibernate use reflection API.They invoke the appropriate methods and instantiate classes through reflection API.

Inner Class: 
*  class inside a class and they are called nested classes.Any non-static nested class is known as inner class. Inner classes are associated with the object of the class and they can access all the variables and methods of the outer class.

Anonymous inner class:
* local inner class without name is known as anonymous inner class.Anonymous inner class always extend a class or implement an interface.it is not possible to define a constructor for an anonymous class.

break: - use break statement to terminate for, while, or do-while loop. can use break statement in switch statement to exit the switch case.

Continue :- use to skips the current iteration of a for, while or do-while loop.

instanceOf: - keyword to check if object belongs to a class or not.

Garbage Colletion:- 
* process of removing unused objects from heap memory.
* use Runtime.getRuntime().gc() or use utility method System.gc() to run garbage collection.

Serialization& deserialiazation : -  convert a Java object to an Stream that is called Serialization. Once an object is converted to Stream, it can be saved to file or send over the network or used in socket connections.ObjectOutputStream in java can be used to convert to output stream.

Deserialization: - process of converting stream data back to Object is called deserialization.ObjectInputStream in Java can be used to convert InputStream to object.

String :-  String is immutable in java,once assinged you cannot change the value.Stored in string constant pool and thread safe.
StringBuilder : is mutable and not thread safe.stores object in heap
StringBuffer : is mutable and thread safe.stores object in heap.





Here in a more simple words:

DOM -Tree model parser(Object based) (Tree of nodes).

-DOM loads the file into the memory and then parse the file.
-Has memory constraints since it loads the whole XML file before parsing.
-DOM is read and write (can insert or delete the node).
-If the XML content is small then prefer DOM parser.
-Backward and forward search is possible for searching the tags and evaluation of the information inside the tags. So this gives the ease of navigation.
-Slower at run time.

SAX

-Event based parser (Sequence of events).

-SAX parses the file at it reads i.e. Parses node by node.
-No memory constraints as it does not store the XML content in the memory.
-SAX is read only i.e. can’t insert or delete the node.
-Use SAX parser when memory content is large.
-SAX reads the XML file from top to bottom and backward navigation is not possible.
-Faster at run time.