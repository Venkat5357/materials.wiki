* How Hashmap works internally in java?
* Hashmap works on the principle of hashing.
* key value pairs are stored in buckets(table array) as an object of entry class which is a static netsted class which implements map.entry interface
* when we call put() method to store (key,value) pairs it uses hashcode() on key object to calculate a hash value that is used to find a bucket where Entry object will be stored.
* When get() method is used to retrieve value, again key object (passed with the get() method) is used to calculate a hash value to find a bucket where that particular key is stored.
* Where hashCode() method helps in finding the bucket where that key is stored, equals() method helps in finding the right key as there may be more than one key-value pair stored in a single bucket.
* In Java 8 hash elements use balanced trees instead of linked lists after a certain threshold is reached while storing values.
* Collision : - result of 2 keys hashing to the same index.
* Avoiding Collision: using linear probing and separate chaining
* linear probing : assigns the next available slot in the table.
* seperate chaining : uses linked list  

* How Hashset Works internally in java?
* Hashset uses Hashmap internally to store it's objects.
* Whenever you create a HashSet object, one HashMap object associated with it is also created. 
* This HashMap object is used to store the elements you enter in the HashSet. 
* elements you add into HashSet are stored as keys of this HashMap object. The value associated with those keys will be a constant.
* Every constructor of HashSet class internally creates one HashMap object.
* Whenever you insert an element into HashSet using add() method, it actually creates an entry in the internally backing HashMap object with element you have specified as it’s key and constant called “PRESENT” as it’s value. This “PRESENT” is defined in the HashSet class as below. private static final Object PRESENT = new Object();
* add() and remove() method of HashSet class internally calls put() and remove method of backing HashMap object by passing the element you have specified as a key and constant “PRESENT” as it’s value
