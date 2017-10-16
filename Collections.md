Limit of array: 
1.fixed size
2. data should be of same data type 
3. No underlined ds, so no ready made method support

Collection: If we want to represent a group of individual objects as a single entity, then we should go for collection.
Collection framework: It contains several classes and interfaces which can be used to represent a group of individual objects as a single entity
Collection(I): 
1.If we want to represent a group of individual objects as a single entity then we should go for Collection
2. Collection Interface defines the most common methods which are applicable for any collection object
3. In general Collection(I) is considered as root interface of Collection framework.
4. There is no concrete class which implements Collection(I) directly.
Difference b/w Collection and Collections:
1.Collection is an interface. If we want to represent a group of individual objects as a single entity, then we should go for Collection
Collections is an utility class present in java.util package to define several utility methods for Collection objects(eg: sorting, searching etc)

2. List(I): It is the child interface of Collection.If we want to represent a group of individual objects as a single entity where duplicates are allowed and the insertion order must be preserved, then we should go for List. 
implementing classes of List are:
a. ArrayList
2. LinkedList
3. vector
4. Stack
In 1.2 version, vector and stack classes were re-engineered to implement List interface.

3. Set(I)It is the child interface of Collection interface. 
If we want to represent a group of individual objects as a single entity where duplicate values are  not allowed and insertion order is not required, then we should go for Set interface
a. First implementation class of Set is HashSet, then LnkedHashSet is child of HashSet

4.SortedSet(I): If we want to represent a group of data as a single entity where duplicates should not be allowed and all objects should be inserted in some sorted order then we should go for SortedSet interface which is child interface of Set(I)
5. NavigableSet(I): Child interface of SortedSet. It contains several methods for navigation purposes
d. TreeSet(): Implementation class of NavigableSet

6.Queue: It is the child interface of Collection. If we want to represent a group of indidual objects prior to processing, then we should go for Queue.
usually, Queue follows FIFO order but we can implement our own Priority order also.
eg: Before sending  mail, all mail ids, we have to store in some data structure, In which order we added mail ids, in the same order only mail should be delivered. For this, Queue is best.

Note: All the above 6 interfaces(Collection, List, Set, SortedSet, NavigableSet, Queue) meant for representing a group of individual objects. if we want to represent a group of objects as key-value pairs, then we have to go for Map

7. Map
a. map is **not **child interface of Collection. If we want to represent a group of objects as key-value pairs, then we should go for Map.
b. Both key and values are objects only, Duplicate keys are not allowed but values can be duplicated

8. SortedMap(I):It is the child interface of Map. If we want to represent a group of key-value pairs according to some **sorting order of keys**, then we should go for SortedMap(I). In SortedMap the sorting should be based on key but not on value.
9. Navigable Map: It is the child interface of SortedMap. It defines several methods for navigation purposes. 

Legacy Characters present in Collection framework:
1. Enumartion(I)
2. Dictionary(AC)
3. Vector(C)
4. Stack(C)
5. Hashtable(C)
6.Properties(C)


Collection(i): If we want to represent a group of individual objects as a single entity , then we should go for Colelction(I). It defines most common methods applicable for any collection object.

Note: There is concrete class which directly implements Collection Interface

List(I):Child interface of Collection. It is used when we want to represent a group of individual objects as a single entity, where duplicates are allowed and insertion order must be preserved. We can preserve insertion order via index and duplicate objects can be differentiated using index. hence index very important role in List.

Underlying datastructure of ArrayList:
1. Re-sizable or grow-able array
2. Duplicates are allowed
3. insertion order is preserved
4. heterogeneous objects are allowed(Except TreeSet and Threemap heterogeneous objects are allowed)
5. null insertion is possible
constructors:
1. ArrayList l = new ArrayList();
Creates an empty arraylist object with default initia capacity 10.
Once arraylist reaches its max capacity then a new arraylist object will be created with 
   **new capacity  = (currentcapacity*3/2) +1**

2. ArrayList l = new ArraLlist(int initial capacity)
creates an empty arraylist object specified initial capacity

3. ArrayList l= new raayList(Collection c)
creates an equivalant arraylist object for the given collection.
 