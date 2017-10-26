MongoDB:
* document database and NOSQL Datbase.
* it works on the concept of collection and document.
* In MongoDB, you don't need to create collection. MongoDB creates collection automatically, when you insert some document.
* 

RDBMS  terminology with MONGODB

Database  -------> Database.
Table     -------> Collection. (group of  mongodb documents,exisits within single database and do not enforce a schema)
Tuple/Row -------> Document. (set of key-value pair.dynamic shcema(can have different fields)))
Column    -------> Field.
Table Join -----> Embedded Documents.
Primary Key  ----> Primary Key(Default key_id) provided by mongodb itself.

Advantages of MongoBD over RDBMS?
* schema less,no complex joins.
* Conversion/mapping of application objects to database objects not needed.
* Uses internal memory for storing the (windowed) working set, enabling faster access of data.

Why MongoDB?
* Document Oriented Storage - Data is stored in the form of JSON style documents.
* index on any attribute.

Where to Use MongoDB?
* Big Data , Content Management and Delivery.

common commands:
* use DATABASE_NAME is used to create database if it doesn't exist, otherwise it will return the existing database.
* show dbs - list aall databases. 
* db.dropDatabase() - used to drop existing database.
* db.createCollection(name, options) - name of the collection to be created and options like capped,autoIndexedId,size,max(max no of documents allowed).
* db.COLLECTION_NAME.drop() - drop a collection.
* db.COLLECTION_NAME.insert(document) or save  - insert a document. - or pass an array to insert multiple documents.
* To insert the document you can use db.post.save(document) also. If you don't specify _id in the document then save() method will work same as insert() method. If you specify _id then it will replace whole data of document containing _id as specified in save() method.
* db.COLLECTION_NAME.find() - find() method will display all the documents in a non-structured way.
* db.mycol.find().pretty() - display the results in a formatted way.

Accessing Data using MongoDB:

* Add spring-boot-starter-data-mongodb dependency in pom.xml
* crete customRepository interface that extends MongoRepository<Customer,String>
* use @@EnableMongoRepositories.