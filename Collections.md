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
If we want to represent a group of individual objects as a single entity where duplicate values are  not allowed and  insertion order is not required, then we should go for Set interface  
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
creates an equivalent arraylist object for the given collection.  

We can use collections to hold and transfer objects from one location to another location(container). To proivde support for this requirement, every collection class by default implements serilizable and clonable ineterfaces.  

ArrayList and Vector classes implements RandomAccess interface so that any random element we can access with the same speed so that we can access any random element with same speed.  

RandomAccess: This interface present in java.util package and it does not contain any methods. It is a marker interface where required ability will be provided automatically by JVM.   

ArrayList is best choice for frequent operation like retrieval operation(because ArrayList implements randocmAccess interface)  

ArrayList is worst choice for operations like adding and removal of objects in the middle   

Diffrences b/w ArrayList n Vector:   

How to get synchronized version of ArrayList object:   
ArrayList is non-synchronized. But we can get synchronized version of ArrayList object by using synchronizedList() of Collections class.  

public static list synchronizedList(List l)  
 ArrayList<String> l = new ArrayList<String>();  
 List l2= Collections.synchronizedList(l);//l is non-synchronized and l2 is synchronized  
Slly. we can synchronized versions of set and map objects by using:  

public static set synchronizedSet(Set s)  
public static set synchronizedMap(Map m)  

LinkedList:

1. Underlying data structure is:  
doubly linkedlist, insertion order is preserved,  

duplicate objects are allowed 

heterogeneous objects are allowed

null insertion is possible

Linkedlist implemets

Serilizable and Clonable interfaces but not RandomAceess interface

LinkedList is best when frequent operation like insertion or deletion in the middle is required

LinkedList is worst choice for frequent operations like retrieval operation

Constructors:
LinkedList l1 = new LinkedList<String>();

creates an empty inkedlist

LinkedList l1 = new LinkedList();

creates an equivalent linkedlist object for the given collection

LinkedList specific methods:

LinkedList is used to develop stacks and queues. to provide support for this requirement , linkedList class defines the methods:

void addFirst()

void addLast()

Object getFirst()

Object getLast()

Object removeFirst()

Object removeLast)

diffs b/w arraylist n linkedlist:

In arrayist elements will be stored in consecutive memory locations, hence retrieval operation will be easy

In LinkedList , elements will not be stored in consecutive memory locations. Hence retrieval operation is not easy

Vector:

underlying data structure:
1. resizable

2. duplicates are allowed

3. heterogeneous elements are allowed

4. Null is allowed

5. Insertion order is preserved

6. Methoda re synchronized

7. Thread safe

8. Implements serializable, Clonable and RandomAccess

Vector:

Vector v = new Vector();

1.creates an empty vector object with default initial capacity 10.  Once vector reaches its max caapcity, then a new vector object will be created with new capacity
               = currentCapacity*2

and the old vector elements will be copied to the new vector element by element.

2. Vector v = new Vector(int initialCapacity);
creates an empty vector object with specified initial capacity

3. Vector v = new Vector(int initialCapacity, int incrementalCapacity);
creates an empty vector object with specified initial capacity and specified incremental Capacity

4. Vector v = new Vector(Collection c);

creates an equivalent vector object for the given collection. This consturctor meant for interconversation b/w collection objects

5. Vector specific methods:
to add:
add(Object o)--for collection
add(int index, Object o) --for List;
1.addElement(Object o)---for vector;

to remove:
 
remove(Object o)--C

 removeElementAt(Object o)--V

 remove(int index)--L

 clear()---C

 removeAllElements()--V

to retrieve element:

 Object get(int index)--L

 Object elementAt()--V

 Object firstElement()--V

 Object lastElement()--V

int size()

int capacity()= currentCapacity*2

Enumeration elements()

Stack:
1. It is child class of Vector. Specially designed class for LIFO order.  
Stack s= new Stack();  
methods:  

push(): add element
pop(): remove element
search() returns  offset(position of the object from top) if the element is available, else returns -1
empty()
peek(): returns object without removing object from stack

3 Cursors of java:
to get objects one by one from collection, we use:  
Enumeration: Available only for legacy classes and not universal cursor, only read , no remove option  
Iterator : for any collection, read and remove operation can be performed
Collection Interface has iterator()  method    
   public Iterator iterator()  
Iterator methods:  
 public object  hasNext() 
 public void remove()    
 public object next()  

Enumeration and Iterator both can be used only for forward direction, not backward  
Cannot add/replace new element  
 
ListIterator child interface of Iterator, only for List objects: 
bidirectional itr  
add/replace elements  
 public ListIterator listIterator()
methods present:
for forward operation:    
public boolean hasNext()  
public object next()  
public int nextIndex()  

for backward operation  

public boolean hasPrevious()  
public object previous()   
public int previousIndex()  
extra operations:   
public void remove()  
public void add(object o)  
public void set(object o)  


Set: Child interface of collection  
If we want to represent a group individual objects as a single entity where duplicates are not allowed and insertion order is not preserved, then set is used  

HashSet: First implementation class of set:  
Underlying ds:  
1. Depending on Hash table  
2. Duplicates are not allowed  
3.every object has Hash code, so object is inserted using Hash code  
4. Null allowed for once  
5. Heterogenious objects are allowed(except Treeset and Treemap, all collections allow this)  
6. Implements Serilizable, Clonable, RandomAcees  
7. Hashing related search operation is best suited 

**** If we try to add duplicate object in hashSet, we wont get any compile or runtime error. add() will return just false  
HashSet s = new hashSet();  
sop(s.add("A"))-will return true  
sop(s.add("A"))--will return false  

Constructors: 
1. HashSet s = new hashSet();  

creates an empty hasshet object with default initial capacity = 16  
and default field ratio = 0.75  
2. HashSet s = new hashSet(int initialCapacity);

3. HashSet s = new hashSet(int initialCapacity,float fieldRatio);    
4.  HashSet s = new hashSet(Collection C); this creates an equivalent hash set for the given collection 

field ratio or load factor: after filling how much ratio, a new hashset object will be created. eg: 0.75 field ratio means after filling 75% ratio, a new hash set object will be created.

LinkedHashset: Child class of hashset  
everything is same with Hashset(including constructors and methods). But it preserves insertion order. Underlying ds is:  
  hashtable + LinkedList

****LinkedHashSet is used mainly to develop cache based applications where duplicates are not alllowed and insertion order is preserved ****

SortedSet: Child interface of Set  

if we want to represent a group of objects as an individual object where duplicates are not allowed and inserted objects are preserved in some sorting order, then we go for SortedSet
methods:
1.first()
2.last()
3.headSet(value): sortedSet having elements <value
4. tailSet(value): sortedSet having elements>=value
5.subSet(value1,value2): sortedSet having elements excluding value1,value2  
to know underlying sorting: 
comparator(): returns comparator object  -for default sorting order it returns null   
default sorting for number-ascending  
same for string-alphabetical order  

TreeSet: Implementation class for SortedSet 
underlying ds is : 
1. balanced tree
2. duplicates are not allowed  
3. Insertion order is not preserved  
4.Heterogeneous objects are not allowed  
5. Null for once is allowed  

It implements Serializable and Clonable but not RandomAccess  

All objects are inserted based on default natural or customized sorting order  
constructors:
TreeSet t = new TreeSet()  
creates empty treeSet where all object will be inserted according to default sorting order  

TreeSet t = new TreeSet(Comparator c)  
creates empty treeSet where all object will be inserted according to customized sorting order  specified by Comparator object

TreeSet t = new TreeSet(Collection c)   
TreeSet t = new TreeSet(SortedSet s)   

Comparable: for default natural sorting order   present java.lang package  it contains compareTo() method 
for  default natural sorting order, objects must be homogeneous and comparable  
string and all wrapper classes implements comparable interface and are comparable but stringbuffer objects are not   
obj1.compareTo(obj2)
obj1= object being inserted  
obj2=object already inserted  
Comparator: for customized sorting, for non comparable and heterogeneous objects also   
methods of comparator:  
compare(obj1,obj2)
equals(obj1,obj2)  

we need to implement only compare as equals already implemented by Object class 







