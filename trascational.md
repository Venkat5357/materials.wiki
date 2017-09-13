Transaction Related

Dirty Read:

* occurs when a transaction is allowed to read data from a row that has been modified by another running transaction and not yet committed.

Non-Repeatable Read:
* non-repeatable read occurs, when during the course of a transaction, a row is retrieved twice and the values within the row differ between reads.

Phantom Read:
* occurs when, in the course of a transaction, two identical queries are executed, and the collection of rows returned by the second query is different from the first.


Trascation Isolation Levels:

ISOLATION_DEFAULT 
* Use the isolation level of the underlying database.

ISOLATION_READ_UNCOMMITTED 
* This is the lowest level of isolation and says that a transaction allows dirty reads, phantom reads and non repeatable reads.

ISOLATION_READ_COMMITTED 
* This level of transcation  prevents dirty reads but allows phantom reads and nonrepeatable reads. This is the default isolation setting for most database and is supported by most databases.

ISOLATION_REPEATABLE_READ 
* This level of transaction  prevents dirty reads and non repeatable reads but allows phantom reads.

ISOLATION_SERIALIZABLE 
* This is the highest isolation level. This level of transaction  prevents dirty reads, non repeatable reads and phantom reads. 


Transaction PROPOGATIONS:

* indicates what should be the behaviour of the given method when it is invoked. 

PROPAGATION_REQUIRED
* This is the default and mostly widely used transaction setting.
* If a transaction already exists then the code will use it otherwise a new transaction is created.
* this attribute tells that the code needs to be run in a transactional context. 


PROPAGATION_SUPPORTS 
* If a transaction exists then the code will use it, but the code does not require a new one.

PROPAGATION_MANDATORY
* Support a current transaction, throw an TransactionRequiredException if none exists.

PROPAGATION_REQUIRES_NEW
* always starts  a new transaction and if an existing transaction is present then it is suspended. 
*When the new transaction is complete then the original transaction resumes. 

PROPAGATION_NOT_SUPPORTED
* Execute non-transactionally, suspend the current transaction if one exists.
* says that transaction is not supported. 

PROPAGATION_NEVER 

* Execute non-transactionally, throw an exception if a transaction exists. However, unlike PROPAGATION_NOT_SUPPORTED, if an existing transaction is present then an exception will be thrown

PROPAGATION_NESTED 

* Executed within a nested transaction if existing transaction is present, if no transaction is present then a new transaction is created.
* Nested transaction is supported out of the box on only certain transaction managers.