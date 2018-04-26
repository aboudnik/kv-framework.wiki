# The purpose
The core KV framework is an extremely simplistic implementation of consistent storage for POJOs.
It provides an opportunity to use various JSR-107 providers or even jdbc to build a  transactional system to store objects in a key-value format.

# Principles
Strong architectural principles make possible the minimalism in design:
## simplicity
clean API, lambda transaction, no state machine, no annotations, persistent references, no concurrency
## portability
no vendor-locks; works on any JSR-107 or even on jdbc data sources
## consistency
coherency cache, ACID behavior for associated objects, supports rollback, optimistic execution

# Getting started
Before start, you need to initialize the context, which is the interface for interaction with 
various providers.

```java
Class[] classes = {ComplexRefTestEntry.class, ComplexTestEntry.class, ComplexTestEntry2.class, MutableTestEntry.class, RefTestEntry.class, TestEntry.class, Person.class};

TransactionFactory.getOrCreateTransaction(IgniteTransaction.class, () -> new IgniteTransaction(Ignition.getOrStart(new IgniteConfiguration())), true)
                .withCache(classes);
```
or for the case of Hazelcast
```java
TransactionFactory.getOrCreateTransaction(HazelcastTransaction.class, () -> new HazelcastTransaction(Hazelcast.newHazelcastInstance()), true);
```

start of transaction becomes possible after that. By using open transaction we 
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
