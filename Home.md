Welcome to the BarnaliGITProject wiki!
1. final classes: no other classes inherit final classes
eg: string class.
why: Use final when sure that all needs has been given since it cannot be improved in future.

2. abstract classes:never instantiated , only sub classed(extended)
why: because the class is too abstract(abstract: only an idea, virtually exists, not physically), it may have absract or concrete methods

3. Interface: it is a contract between the interface and the class that the class will always implement the methods declared in interface. eg: interface Bounceable defines objects which can bounce.
both ball and Tire can bounce. But both dont share any inheritance relationship. Ball is toy and Tire is java.lang.Object.
But both are things that can bounce. 

What is abstract and interface:
abstract: what an object is
interface: what an object can do
When we talk about abstract classes we are defining characteristics of an object type; specifying what an object is.
When we talk about an interface and define capabilities that we promise to provide, we are talking about establishing a contract about what the object can do.
An interface basically defines a contract, that any implementing class must adhere to(implement the interface members). It does not contain any code.

On the other hand, an abstract class can contain code, and there might be some methods marked as abstract which an inheriting class must implement.

From java 8 onwards interface can contain default and static methods 
difference between abstract and interface from java 8:

abstract class allows protected and private methods which interface does not
multiple no of interface can be implemented while only one abstract class can be extended



Example(a very rudimentary one!):Consider a base class called Customer which has abstract methods like CalculatePayment(), CalculateRewardPoints() and some non-abstract methods like GetName(), SavePaymentDetails().

Specialized classes like RegularCustomer and GoldCustomer will inherit from the Customer base class and implement their own CalculatePayment() and CalculateRewardPoints() method logic, but re-use the GetName() and SavePaymentDetails() methods.

Note: From java 8, 
1. default methods can be added to interface
2. static methods also can be added in interface

Consider using abstract classes if any of these statements apply to your situation:

1. You want to share code among several closely related classes.
2. You expect that classes that extend your abstract class have many common methods or fields, or require access modifiers other than public (such as protected and private).
3. You want to declare non-static or non-final fields. This enables you to define methods that can access and modify the state of the object to which they belong.

Consider using interfaces if any of these statements apply to your situation:

1. You expect that unrelated classes would implement your interface. For example, the interfaces Comparable and Cloneable are implemented by many unrelated classes.
2. You want to specify the behavior of a particular data type, but not concerned about who implements its behavior.
3. You want to take advantage of multiple inheritance of type.

 A private member is only accessible within the same class as it is declared. A member with no access modifier is only accessible within classes in the same package. A protected member is accessible within all classes in the same package and within subclasses in other packages

Multithreading:
Multitasking: Executing multiple tasks simultaniously
two type:
1. Process based multitasking: executing multiple tasks simultaneously where each task is a separate independent program(process). This is OS level.eg: while typing a java program in editor, we can listen audio songs from same system, ownlaod file form net at same time. All these tasks will be executed simultaneously and independent of each other. Hence it is process based multitasking. Its best suitable at OS level
2. Multi-threading: 
Executing multiple tasks simultaneously where each task is separate independent part of same program. Each independent part of the program is called thread.It is program level multitasking. Important areas of multithreaidng are: to develop multimedia graphic, to develop animations, to develop video games. Every web or application server maintains separate threads to take care of separate requests. tom cat server maintains 60 threads by default to maintain requests. So to develop web and application servers multithreading is used.
multi tasking is to improve response time of system, to reduce system idle time. performance of system
What is thread: separate flow of execution
Ways to define thread:
1. extending Thread class
2. Implementing Runnable interface
Thread Scheduler: It is part of JVM. It schedules thread execution. ie. thread scheduler follows some algorithm to define the order of execution of threads. And this algorithm varies JVM to JVM. So its not possible to say thread execution order and exact output. But we can provide several possible o/u
Diff b/w star() and run() method://impt:
1.t.start() will create a separate thread of execution which will do the job.
2.t.run() will be considered as just a normal call by main thread, a separate thread of execution wo't be created.
3.Therad.start() method is responsible for starting my thread:
a. Register the thread with Thread Scheduler.
b. Perform all other mandatory activities.
c. After that invoke run() method.
So w/o executing Thread.start() method there is no chance of starting a new thread in java
So,Thread.start() is the heart of multithreading

4.overloading of run method is possible but thread.start() will call only no arg run() method.Other run() methods we have to explicitly call

5.If we are not overriding run method, Thrad.run() method will be executed which has empty implementation. Hence we won't get any o/p. It is highly recommended to override run. else dont go for multithreading

6.Overriding of start method:if we override start(). the Thread.start() won't get executed, child class start method will be called as a normal method, so no new thread will get created.
So run() method also won't get executed. So its not recommended to override start method. Otherwise dont go for multi threading
7. Child thread responsible for executing run() method. Remaining code is executed by main thread.

8.Life cycle of a thread:

MyThread t = new MyThread() -->new/born then t.start() -->ready/runnable then thread scheduler allocates processor-->Running--------if run() completes-->Dead
After starting a thread if we try to restart the same thread, we will get belwo excption:
Exception in thread "main" java.lang.IllegalThreadStateException
Note: Thread class itself implements Runnable interface

Defining a Thread Runnable interface:

its in java.lang package, it contains only run() method
1. Although we implement Runnable, to start a new thread, we have to call Thread class only and pass the MyRunnable object as an argument to while creating Thread class object ie 
MyRunnable r = MyRunnable();
 Thread t   =new Thread(r);//r is called target Runnable

	
Which method of defining thread is better:
Implementing Runnable is better than extending Thread class

because after extending Thread class, we wont be able to extend any more class so we are losing inheritance benefit
but after implementing Runnable, we can extend other class
Also there are performance issue with extending Thread class

Thread constructors:
Thread t2 = new Thread();
Thread t1 = new Thread(r);
Thread t2 = new Thread(String name);
Thread t2 = new Thread(Runnable r,String name);
Thread t2 = new Thread(ThreadGroup g ,String name);
Thread t2 = new Thread(ThreadGroup g ,Runnable r);
Thread t2 = new Thread(ThreadGroup g ,Runnable r,String name);
Thread t2 = new Thread(ThreadGroup g ,Runnable r,String name, long stacksize);
Every thread in java has a name. 
Thread.currentThread
public final String getname()
public final String setname("name")

Thread Priority:
1 to 1o
Thread.MAX_PRIORITY=10;
Thread.MIN_PRIORITY=1;
Thread.NORM_PRIORITY=5;
a.Thread Scheduler will allot processor to the thread which is having higher priority.
b. If 2 threads have same priority , we cannot tell exact execution order. It depends on Thread scheduler
public final int getPriority()
public final void setPriority(int p)
p=1 to 10, other than this range runtime exception:  java.lang.IllegalArgumentException
default priority of main thread is =5
priority for child threads are the priority inherited from parent thread

Important Methods:
yield():yield method causes to pause current executing thread to give the chance for waiting threads of same priority(purpose).
If there is no waiting thread or all waiting threads have lower priority,then same thread can continue its execution.
If multiple threads are waiting with same priority, then which waiting thread will get the chance, we cannot expect, it depends on thread scheduler
The thread which has yielded(left processor), when it will get the chance again, it depends on Thread scheduler and we cannot predict exactly:
public static native void yiled()
Note:some platform(OS) does not provide support for yield method

join() method: join method is called by a thread(t1) on another thread(t2) if it wants to wait for another thread to complete its job.
t1 calls join() on t2 as:
t2.join();
t1 enters into waiting state immediately untill t2 completes. Once t2 compltes, t1 can continue its execution

3 overloaded join methods are three:
public final void join();
public final void join(long ms);
public final void join(long ms, int ns);
join throws InterruptedException which is checked exception, so use try/catch or throws block

1. waiting of child thread until main thread completes:
2. if main thread calls join() on child thread and child thread calls join() on main, then both will wait for each other and it will be like deadlock
3.if a thread call join() on itself then program will stuck and its like deadlock

sleep():
1. If a thread dont want to perform any operation for a particular amount of time, then we should go for sleep()
signature: public static native void sleep(long ms)

Interruption:
1. How a thread can interrupt another thread: A thread can interrupt a sleeping thread or waiting thread by using interrupt() method of Thread class
public void interrupt
2. If the target thread is not in sleeping state, then there is no impact of interrupt() immediately until target thread enters into sleeping or waiting state. Once the target thread enters into sleeping or waiting state, interrupt() will target the thread.  If the target thread never enters into sleeping state, then interrupt call will be wasted

Synchronized:
applicable only on method or block. Synchronized methods or blocks can be executed by only one thread at a time and data inconsistency problem will not be created
disadvantage: it increases waiting time of threads and creates performance problem. So if there is no specific requirement, then synchronized keyword should not be used

how it works: every object in java has a unique lock. For synchronization only lock will come to picture.Synchronization works on the basis of lock. if synchronized is applied, then if first thread wants to execute on a object, then it have to acquire the lock. and any other thread wanting to execute on that object has to wait to acquire the lock. Once first thread completes its execution , it releases the lock and waiting thread can acquire now the lock and perform operation on it. Acquiring and releasing lock is internally taken care by JVM, programmer does not have to worry about it

important note: lock is based on object, not on method or block. So no synchronized method or block(whatever number of methods or blocks it may be) on one object cannot be executed by second thread at the same time 
case study: 
1.
                Display  d1 = new Display();
		Display  d2 = new Display();
		MyThread t1 = new MyThread(d1, "Barnali");
		MyThread t2 = new MyThread(d2, "Mukund");
 If multiple threads work on same java object, then synchronization is required

 If multiple threads work on different java object, then synchronization is not required

2. If a thread wants to execute a 'static synchronized' method then it has to acquire class level lock,
so another thread has to wait to acquire the class level lock to execute the method even though it is called on different object.
class level lock: every class in java has this unique lock.

3. When a thread is executing static synchronized method, the remaining threads are not allowed to execute any static synchronized method of that class simultaneously. But remaining threads are allowed to execute:
1. normal static method
2. synchronized instance method
3. normal instance method

block level synchronization:
if a thread can get lock of current object or a particular object, then only it is allowed to execute that part of code

Race condition: If multiple threads operates simultaneously on same code, then there ma be data inconsistency. This is called Race condition. This problem can be overcome by using synchronized keyword

Inter-Thread communication: Two threads can communicate using wait(), notify() and notifyAll().
The thread which is expecting updation is responsible to callwait(). after that threa will enter into waiting state
The tread which is responsible to perform updation, after performing update, it is responsible to call notify() method, then waiting thread will get that notification and continue its execution with those updated items.

impt. note: 
1. wait(), notify() and notifyAll() are present in Object class because : they can be called on any java object
             start(), join(),sleep() etc,can be called only on thread objects, so they are present only on Thread class.

2. If a thread need to call wait(),notify() and notifyAll() method on any java object , then it has to be owner of that object. To be owner of an object, a thread has to obtain the lock on that object. So, to obtain the lock object, the code must be inside synchronized code, otherwise it will throw IllegalMonitorException runtime exceotion

3. If a thread calls wait() on any object, then immediately releases the lock of that particular object and enters into waiting state

4. If a thread calls these notify() on any object, then it releases lock of that object, but may not immediately.
Except wait(), notify() and notifyAll(), there is  no other method where thread releases the lock.

5. wait() throws inerruptedException
and overloaded 3 methods:
wait()
wait(long ms)
wait(long ms, int ns)
Thread.sleep(0,1):sleep method is not recommended for waiting as we dnt know exct time of execution by other thread
tc.join():join is also not recommended for update operation, as after updation, the thread will take more time to execute other lines and the other thread waiting on it has to wait unnecessarily which will degrade performance 
		
6. without synchronized keyword these 3 methods will throw java.lang.IllegalMonitorStateException

7.Producer-consumer problem: Producer thread is responsible to produce items to the queue and consumer thread is responsible to consume items from the queue. if Q is empty, then consumer thread will call wait method and enter into waiting list. After producing items to the Q, producer thread is responsible to call notify() , and then waiting consumer thread will get notification an continue its execution with updated items

8. We can use notify() to give notification for only 1 waiting thread. if multiple threads are waiting, then only 1 thread will be notified and remaining threads have to wait for further notification. Which thread will be notified we cannot tell. It depends on JVM.
9. we can use notifyAll() to give notification to all waiting threads of a particular object. Even though multiple threads are notified but execution will be performed one by one thread. Because only one lock is available. 

10. On which object we are calling wait(),thread require the lock of that particular object. eg: if we are calling wait() on s1 object, then we have to get lock of s1 obeject , but not on s2 object.

Deadlock:
synchronized keyword is the only reason for deadlock.
		

Daemon Thread:

Threads which are executing in background is called daemon thread.
ex: 1. garbage collector
2. signal dispatcher
3. attach listener
a.Daemon thread provides support to non daemon(main) threads. eg: if main thread runs with low memory, then jvm runs gc to destroy useless objects so that number of bytes of free memory will be improved. With this free memory,  main thread can continue its execution. 
b.Daemon threads have low priority. But based on requirement, daemon threads can run with high priority also.
eg: gc runs with 1, but when there is low memroy, jvm increases its priority to 10.
public boolean isDaemon()//to check daemon nature of a thread
public void setDaemon(boolean true/false)//to set true/false for a thread

c. we can change daemon nature of a thread before starting them, once we start, them and if we try to change it then we will get exceotion: IllegalThreadStateException
d. By default main thread is always non-daemon
and for all other threads, daemon nature will be inherited from parent to child, ie. if parentbthread is daemon, then automatically child thread is also daemon.

e. main thread can never be changed to daemon thread because main thread is created by jvm.
All other threads; daemon nature can be changed

f. last daemon thread terminates automatically all other daemon threads irrespective of thier position

Thread is based on 2 concepts:
1. green thread model
2. Native os model

1. green thread: w/o taking underlying OS support, jvm completely managed green thread, very few OS like solaris supports green thread model and it is depricated
2. Native os model: jvm manages thiese thread with help of underlying OS