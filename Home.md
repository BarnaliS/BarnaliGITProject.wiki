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


The rare situations I've used abstract classes is when i have some default functionality that the inheriting class might not be interesting in overriding, in say an abstract base class, that some specialized classes inherit from.

Example(a very rudimentary one!):Consider a base class called Customer which has abstract methods like CalculatePayment(), CalculateRewardPoints() and some non-abstract methods like GetName(), SavePaymentDetails().

Specialized classes like RegularCustomer and GoldCustomer will inherit from the Customer base class and implement their own CalculatePayment() and CalculateRewardPoints() method logic, but re-use the GetName() and SavePaymentDetails() methods.

You can add more functionality to an abstract class(non abstract methods that is) without affecting child classes which were using an older version. Whereas adding methods to an interface would affect all classes implementing it as they would now need to implement the newly added interface members.
An abstract class with all abstract members would be similar to an interface.
Note: From java 8, 
1. default methods can be added to interface
2. static methods also can be added in interface

 A private member is only accessible within the same class as it is declared. A member with no access modifier is only accessible within classes in the same package. A protected member is accessible within all classes in the same package and within subclasses in other packages