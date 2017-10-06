**How Hashmap works internally in java?**
* Hashmap works on the principle of hashing.
key value pairs are stored in buckets(table array) as an object of entry class which is a static netsted class which implements map.entry interface.when we call put() method to store (key,value) pairs it uses hashcode() on key object to calculate a hash value that is used to find a bucket where Entry object will be stored. When get() method is used to retrieve value, again key object (passed with the get() method) is used to calculate a hash value to find a bucket where that particular key is stored. Where hashCode() method helps in finding the bucket where that key is stored, equals() method helps in finding the right key as there may be more than one key-value pair stored in a single bucket.
In Java 8 hash elements use balanced trees instead of linked lists after a certain threshold is reached while storing values.
 Collision : - result of 2 keys hashing to the same index.
 Avoiding Collision: using linear probing and separate chaining
linear probing : assigns the next available slot in the table.
 seperate chaining : uses linked list.

**LinkedHashMap works in java?**
 * LinkedHashmap is combination of both LinkedList and HashMap
 * LiknedHashMap maintain a linkedList of elements in order of being inserted or being accessed along with storing elements(key and value) in HashMap.
 * LinkedHashMap uses an array of Entry objects (Entry[] table) to store elements and maintain two referenes(Entry<K,V> before, after;) to form a doubly linkedList. 
 * Entry class extends HashMap Entry class and add two references for interconnecting elements to be added in map via put method.
 *For maintaining a doubly linkedList, LinkedHashMap uses a reference head of Entry type and initializes it before any entries are inserted into the map.

**How Hashset Works internally in java?**
* Hashset uses Hashmap internally to store it's objects. Whenever you create a HashSet object, one HashMap object associated with it is also created. This HashMap object is used to store the elements you enter in the HashSet. elements you add into HashSet are stored as keys of this HashMap object. The value associated with those keys will be a constant. Every constructor of HashSet class internally creates one HashMap object. Whenever you insert an element into HashSet using add() method, it actually creates an entry in the internally backing HashMap object with element you have specified as it’s key and constant called “PRESENT” as it’s value. This “PRESENT” is defined in the HashSet class as below. private static final Object PRESENT = new Object();add() and remove() method of HashSet class internally calls put() and remove method of backing HashMap object by passing the element you have specified as a key and constant “PRESENT” as it’s value

**How Arraylist internally works in java?**
* ArrayList internally uses  array  object to add(or store) the elements. The array of ArrayList is resizable (or dynamic)
* when we create new arraylist with no args constructor by default it's initail capacity is 10.
* When we add an element to an ArrayList it first verifies whether it has that much capacity in the array to store new element or not, if not then the new capacity is calculated which is 50% more than the old capacity and the array is increased by that much capacity (Actually uses Arrays.copyOf which returns the original array increased to the new length).
When elements are removed from an ArrayList space created by the removal of an element has to be filled in the underlying array. That is done by Shifting any subsequent elements to the left.

**LinkedList internally works in Java?**

* Uses Doubly linkedlist as underlying data sturcture.
* LinkedList class implements List and DeQue interfaces.
* with in linkedlist class there is a private static class Node which provides the structurue for a node in a doubly linked list.it has item variable for holding value and two reference to Node class itself for connecting next and previous nodes.
*linkFirst() method is used to add an element at the beginnig of the list.
* when we call add() method its internally calls the linkLast() method to add elements to the list



**clear vs RemoveAll(Collection c)?**
 * clear() method is fast because it gives you O(n) performance, while removeAll which is inherited from AbstractCollection(Collection c) gives O(n^2) performance.
 * clear method loop over ArrayList and assign null to every element to make them eligible for garbage collection, of course if there is no external reference.
 * removeAll() iterate over the collection, checking each element returned by the iterator, in turn, to see if it's contained in the specified collection.  If it's present the it is removed from this collection by using Iterator's remove method. Because of using contains() method, removeAll() performance goes into the range of O(n^2)

* Treemap implements NavigableMap and uses red-black tree as underlying datastructure.
*java.util.NavigableMap is an interface is a subtype of the java.util.SortedMap interface.
* Navigable map provides convenient navigation method like lowerKey, floorKey, ceilingKey and higherKey, and provide ways to create a Sub Map from existing Map in Java
* sortedMap is a interface and TreeMap is the class implementing it.