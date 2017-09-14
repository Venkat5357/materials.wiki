* [Cloning](https://github.com/Venkat5357/materials/wiki/cloning)

Hashmap works on the principle of hashing 
stores key value pairs in buckets as an object of entry class which is a static netsted class which implements map.entry interface
when put method is called to store (key,value) pair hashmap implementation calls hashcode on key object to calculate a hash that is used to find a bucket where Entry object will be stored.

When get() method is used to retrieve value, again key object (passed with the get() method) is used to calculate a hash which is then used to find a bucket where that particular key is stored.

Where hashCode() method helps in finding the bucket where that key is stored, equals() method helps in finding the right key as there may be more than one key-value pair stored in a single bucket.

In Java 8 hash elements use balanced trees instead of linked lists after a certain threshold is reached while storing values.