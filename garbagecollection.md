How Garbage Collection works in Java?
* Garbage collection is a mechanism provided by Java Virtual Machine to reclaim heap space from objects which are eligible for Garbage collection
* Garbage Collection in Java is carried by a daemon thread called Garbage Collector.
* Before removing an object from memory garbage collection thread invokes finalize() method of that object to perform any sort of cleanup required.
* we as programmers cannot force garbage collection in java.it will only trigger if JVM thinks it needs a garbage collection based on java heap size.

* methods like System.gc() and Runtime.gc() is used to send request of Garbage collection to JVM but it’s not guaranteed that garbage collection will happen
* if no memory space for creating a new object in Heap JVM will throw OutofMemomyError.
* different kinds of garbage collector available in Java to collect different area of heap memory e.g. you have serial, parallel and concurrent garbage collector in Java
* new collector called G1 (Garbage first) are also introduced in JDK 1.7
* Garbage collection works by employing several GC algorithm e.g. Mark and Sweep.

When an Object becomes Eligible for Garbage Collection?

* object becomes eligible for garbage collection if all of it's references are null.
* All references to that object explicitly set to null e.g. object = null.
* The object is created inside a block and reference goes out scope once control exit that block.
*  Parent object set to null.

* Cyclic dependencies are not counted as the reference so if object A has a reference to object B and object B has a reference to Object A and they don't have any other live reference then both Objects A and B will be eligible for Garbage collection.

Heap Generations for Garbage Collection in Java?

* Objects are created in heap in Java irrespective of their scope e.g. local or member variable.
* Heap is divided into three parts or generations for the sake of garbage collection in Java, these are called as Young generation, Tenured or Old Generation and Perm Area of the heap.


