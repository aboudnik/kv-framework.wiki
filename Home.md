This framework provides an opportunity to use various JSR-107 providers and organizes a 
transactional system for accessing given caches and storing objects in a key-value format.  

Before you start, you need to initialize the context, which is the interface for interaction with 
various providers, after that start of transaction becomes possible. Using open transaction we 
can save objects in persistent storage, search for objects in it by class (used as the class 
of the object stored in the value) and the key, as well as delete previously saved objects. 
After describing the actions with object required, transaction may be closed in two ways: 
saving the state of the objects after the actions described in the transaction are done(commit), 
or going back to the state before the transaction begins (rollback). In case of an unexpected
error, an exception is thrown during the execution of the actions and a rollback occurs. After
the completion of the commit transaction, all the changes made are stored in the store in a 
key-value format, where the current state of the object is the value, and the key is the 
result of the operation for obtaining the key, called on this object (usually this is the 
value stored in one of the object fields). In the case of rollback, no changes are made 
to the data stored in the persistent storage.  
For the convenience of the user, links are implemented - objects that store the class and 
object of this class - assumed that it may be used as reference to an object

Assumptions:

  * Unified persistant key-value storage (JSR-107 compatible)