* [Cloning](https://github.com/Venkat5357/materials/wiki/cloning)
* [Collections](https://github.com/Venkat5357/materials/wiki/collections)

Hashmap works on the principle of hashing.key value pairs are stored in buckets(table array) as an object of entry class which is a static netsted class which implements map.entry interface
when we call put() method to store (key,value) pairs it uses hashcode() on key object to calculate a hash value that is used to find a bucket where Entry object will be stored.

When get() method is used to retrieve value, again key object (passed with the get() method) is used to calculate a hash value to find a bucket where that particular key is stored.

Where hashCode() method helps in finding the bucket where that key is stored, equals() method helps in finding the right key as there may be more than one key-value pair stored in a single bucket.

In Java 8 hash elements use balanced trees instead of linked lists after a certain threshold is reached while storing values.

Collision : - result of 2 keys hashing to the same index.

Avoiding Collision: using linear probing and separate chaining

linear probing : assigns the next available slot in the table.
seperate chaining : uses linked list  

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