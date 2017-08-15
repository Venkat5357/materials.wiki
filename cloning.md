Cloning :- 
* Cloning is a process of creating an exact copy of an existing object in the memory.
* In java, clone() method of java.lang.Object class is used for cloning process. 
* This method creates an exact copy of an object on which it is called through field-by-field assignment and returns the reference of that object. 
* The objects which implement Cloneable interface are only eligible for cloning process.
* Cloneable interface is a marker interface which is used to provide the marker to cloning process.
* The default version of clone() method creates the shallow copy of an object. 
* To create the deep copy of an object, you have to override the clone() method. 

Shallow Copy In Java :

* The shallow copy of an object will have exact copy of all the fields of original object.
* If original object has any references to other objects as fields, then only references of those objects are copied into clone object, copy of those objects are not created. That means any changes made to those objects through clone object will be reflected in original object or vice-versa.
Ex : - super.clone();

Deep Copy in Java:- 
* Deep copy of an object will have exact copy of all the fields of original object just like shallow copy. But in additional, if original object has any references to other objects as fields, then copy of those objects are also created by calling clone() method on them.
* To create a deep copy of an object, you have to override the clone() method

Ex : - Student student = (Student) super.clone();