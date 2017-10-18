How Garbage Collection works in Java?
* Garbage collection is a mechanism provided by Java Virtual Machine to reclaim heap space from objects which are eligible for Garbage collection
* Garbage Collection in Java is carried by a daemon thread called Garbage Collector.
* Before removing an object from memory garbage collection thread invokes finalize() method of that object to perform any sort of cleanup required.
* we as programmers cannot force garbage collection in java.it will only trigger if JVM thinks it needs a garbage collection based on java heap size.
* methods like System.gc() and Runtime.gc() is used to send request of Garbage collection to JVM but it’s not guaranteed that garbage collection will happen.
* if no memory space for creating a new object in Heap JVM will throw OutofMemomyError.
* different kinds of garbage collector available in Java to collect different area of heap memory e.g. you have serial, parallel and concurrent garbage collector in Java.
* new collector called G1 (Garbage first) are also introduced in JDK 1.7
* Garbage collection works by employing several GC algorithm e.g. Mark and Sweep.

When an Object becomes Eligible for Garbage Collection?

* object becomes eligible for garbage collection if all of it's references are null.
* In other words an object is picked by the garbage collector if it cannot be reached by any live thread or it does not have any static reference.
* All references to that object explicitly set to null e.g. object = null.
* The object is created inside a block and reference goes out scope once control exit that block.
*  Parent object set to null.
* if an object has only lived weak references via WeakHashMap it will be eligible for garbage collection

* Cyclic dependencies are not counted as the reference so if object A has a reference to object B and object B has a reference to Object A and they don't have any other live reference then both Objects A and B will be eligible for Garbage collection.

Heap Generations for Garbage Collection in Java?

* Objects are created in heap in Java irrespective of their scope e.g. local or member variable.
* Heap Memory  is divided into three parts - Young generation, Tenured or Old Generation and Perm Area of the heap.
* New Generation is further divided into three parts known as Eden space, Survivor 1 and Survivor 2 space.
* when an object first created in heap its created in new generation inside Eden space and after subsequent minor garbage collection if an object survives its gets moved to survivor 1 and then survivor 2 before major garbage collection moved that object to old or tenured generation.


Types of Garbage Collectors:
* Serial Garbage Collector
* Parallel Garbage Collector (or) throughput collector.
* CMS Garbage Collector.
* G1 Garbage Collector

* we the programmers can choose the type of garbage collector to be used by the JVM by passing the choice as JVM Argument.

* Serial Garbage Collector:-
* works by holding all the application threads. It is designed for the single-threaded environments.
* uses just a single thread for Garbage Collection.
* The way it works by freezing all the application threads while doing garbage collection may not be suitable for a server environment. 
*  best suited for simple command-line programs.
* Turn on the -XX:+UseSerialGC JVM argument to use the serial garbage collector.

* Parallel Garbage Collector:
* default garbage collector of the JVM.
* uses multiple threads for Garbage Collection.
* it also freezes all the application threads while performing Garbage Collecton.
* Turn on the -XX:+UseParallelGC  JVM argument to use the serial garbage collector.

Concurrent Mark Sweep (CMS) garbage collector:
* uses multiple threads to scan the heap memory to mark instances for garbage collection and then sweep the marked instances.
* holds all the application threads in the following two scenarios only,- while marking the referenced objects in the tenured (OR) OLD generation space.
if there is a change in heap memory in parallel while doing the garbage collection.
* CMS collector uses more CPU to ensure better application throughput.if we allocate more CPU for better performance then CMS garbage collector is the preferred choice over the parallel collector.
* Turn on the XX:+USeParNewGC JVM argument to use the CMS garbage collector.

G1 Garbage Collector:
*  used for large heap memory areas.
* separates the heap memory into regions and does collection within them in parallel.
* Turn on the –XX:+UseG1GC JVM argument to use the G1 garbage collector.

GC Optimization Options:
* -Xms	Initial heap memory size
* -Xmx	Maximum heap memory size
* -Xmn	Size of Young Generation
* -XX:PermSize	Initial Permanent Generation size
* -XX:MaxPermSize	Maximum Permanent Generation size

Garbage Collection Monitoring and Analysis:
* Java VisualVM  is available with the Java SE SDK installation for free. Just have a look at the bin folder of your Java JDK installation. \Java\jdk1.8.0\bin is the path. There are many other tools available along with the javac and java tools. jvisualvm is one among them.



Memory leak:-
* object, which is supposed to be collected but still lives in memory due to unintentional strong reference then it's known as a memory leak in Java
* ThreadLocal variables in Java web application can easily cause the memory leak

