FetchType.LAZY = Doesn’t load the relationships unless explicitly “asked for” via getter
FetchType.EAGER = all dependent entities are automatically loaded in memory from database.

**JPA INHERITANCE STRATEGIES:**
* SINGLE TABLE,JOIN TABLE,TABLE PER CONCRETE CLASS
* SINGLE TABLE - MAPS ALL Fields from both super and subclasses and creates a single table.discriminator value plays key role in differentiating the values.(@Discriminator)
* JOIN TABLE - shares the referenced column which contains unique values to join the table. (@PrimaryKeyJoinColumn(referencedColumnName="sid")).
* TABLE_PER_CLASS - create a table for each sub entity and all attributes will also be mapped to columns of the child entity tables.

User @OneToOne(fetch=FetchType.EAGER)  or @OneToOne(fetch=FetchType.LAZY) 

**JPA Cascade EVENTS:**
* propagate entity state changes from parent to child entities.
* By default events are not propagated.
The cascade types supported by the Java Persistence Architecture are as below:

CascadeType.PERSIST : means that save() or persist() operations cascade to related entities.
CascadeType.MERGE : means that related entities are merged when the owning entity is merged.
CascadeType.REFRESH : does the same thing for the refresh() operation.
CascadeType.REMOVE : removes all related entities association with this setting when the owning entity is deleted.
CascadeType.DETACH : detaches all related entities if a “manual detach” occurs.
CascadeType.ALL : all entity state changes are propogated to child entities.

@Entity Relationships:-
* OnetoOne -> default is Join Column mapping  and default fetch type is EAGAR
* ManytoOne-> default is Join Column mapping  and default fetch type is EAGAR.
* OnetoMany -> default is Join table mapping  and default fetch type is lazy.
* ManytoMany ->  default is Join table mapping and default fetch type is lazy.

* Entity manager javax.persistence.EntityManager provides the operations from and to the database, e.g. find objects, persists them, remove objects from the database,

JPA ENTITY LifeCycle:
1) New / Transient: An object is instantiated but not yet associated with an Entity Manager and has no representation in the database. - when create new object using new 
2) Managed / Persisted. - when called persist() or find()
3) Detached: Detached entity objects are objects in a special state in which they are not managed by any EntityManager but still represent objects in the database. Detached objects are often returned from a persistence tier to the web layer where they can be displayed to the end-user in some form. Changes can be made to a detached object, but these changes won\'t be persisted to the database until the entity is reassociated with a persistence context (the entity is merged back to an EntityManager to become managed again). -> used detach() method.
4) Removed. -> when called remove() method.
* Detached objects can be attached to any EntityManager by using the merge method

Hibernate Specific Cascade Types:

orphan removal: =  which removes an owned object from the database when it’s removed from its owning relationship.

Hibernate N+1 Problem:
* Hibernate n+1 problems only comes for one to many relationship.
* N+1 problem occurs if the first query gives the primary object and the second query gives all the child objects for each of the unique primary objects returned.
* 3 way to resolve the problem
* Using HQL fetch join(ex: from Department d join fetch d.employees Employee)
* Left outer join (ex: SELECT * FROM Department d LEFT OUTER JOIN Employee e ON d.id = d.department_id)
* Using Criteria query (EX: Criteria criteria = session.createCriteria(Department.class);
criteria.setFetchMode("employees", FetchMode.EAGER);

* Hibernate get() vs load() 
* get() loads the data as soon as it's called where as load() returns a proxy object and loads data only when it’s actually required, so load() is better because it support lazy loading.
* load() throws exception when data is not found.


Hibernate Cache:- 
* different types of Cache :- First Level Cache , Second Level Cache , Query Cache
* First Level Cache - 
* first level cache is associated with the Session object and enabled by default and no way to disable it.provides methods through to  delete selected objects from the cache or clear the cache completely.

* second level cache is disabled by default but can enabled through configuration.
* set <property name="hibernate.cache.use_second_level_cache">true</property> in hibernate-config.xml.
* Query cahce: hibernate can also cache result set of a query.it caches only identifier values and results of value type.

save() vs persists():
* difference between save and persist is there return type
* persist also INSERT records into database but return type of persist is void while return type of save is Serializable object
* persist() method guarantees that it will not execute an INSERT statement if it is called outside of transaction boundaries.

