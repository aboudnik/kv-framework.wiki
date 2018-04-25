The core KV framework is an extremely simplistic implementation of consistent storage for POJOs.
This framework provides an opportunity to use various JSR-107 providers and organizes a 
transactional system for accessing given caches and storing objects in a key-value format.  

Before start, you need to initialize the context, which is the interface for interaction with 
various providers, start of transaction becomes possible after that. By using open transaction we 
can save objects in persistent storage, search for objects in it by class (used as the class 
of object stored in value) and key, as well as delete previously saved objects. 
After describing required actions with object, transaction may be closed in two ways: 
saving the state of the objects after the actions described in the transaction are done (commit), 
or going back to the state before transaction begins (rollback). In case of an unexpected
error, an exception is thrown during the execution of actions and a rollback occurs. After
completion of commit, all changes made are saved in the persistent storage in a 
key-value format, where the current state of the object is the value and the key is the 
result of the operation for obtaining the key called on this object (usually this is some 
value stored in one of the object fields). In case of rollback, no changes are made 
to the data stored in persistent storage.  
For the convenience of the user, links are implemented - objects that store the class and 
object of this class - assumed that it may be used as reference to an object

Assumptions:

Framework has been built on top either one:
* Key-Value storage (JSR-107 compatible) implementation
* jdbc data source
