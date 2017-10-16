* The structural design patterns simplifies the structure by identifying the relationships.
* These patterns focus on, how the classes inherit from each other and how they are composed from other classes.

Types of structural design patterns

There are following 7 types of structural design patterns.

* Adapter Pattern
* also a refactoring pattern.
* used so that 2 unrelated interfaces can work together.
* object that join these 2 unrelated intefaces i called as adapter.
* good for connecting new code to legacy code without having to change the exisitng code.
* typically used to adapt or integrate a new client with legacy code.
* ex: arrays.asList method 
* Bride Pattern
* Composite Patterns
* Decorator Pattern
* also known as wrapper.
* allows to add new functionality to an existing object without altering it's structure at runtime.
* inheritance based.
* there is a common component but functionality is added to each sub components.
Pitfalls: end up adding new class for every feature added. ex: java io classes  fileReader,BufferReader
* Facade Pattern -
* provides as simplified interface to a complex set of interfaces in a subsystems.
* usually a refactoring pattern.
* typically used to cleanup code.
* involves a single class which provides simplified methods required by the client.
* define high level inteface that makes the subsytems easier to use.

* Flyweight Pattern
* proxy pattern