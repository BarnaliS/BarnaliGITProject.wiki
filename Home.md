Welcome to the BarnaliGITProject wiki!
1. final classes: no other classes inherit final classes
eg: string class.
why: Use final when sure that all needs has been given since it cannot be improved in future.

2. abstract classes:never instantiated , only sub classed(extended)
why: because the class is too abstract(abstract: only an idea, virtually exists, not physically), it may have absract or concrete methods

3. Interface: it is a contract between the interface and the class that the class will always implement the methods declared in interface. eg: interface Bounceable defines objects which can bounce.
both ball and Tire can bounce. But both dont share any inheritance relationship. Ball is toy and Tire is java.lang.Object.
But both are things that can bounce. 

 A private member is only accessible within the same class as it is declared. A member with no access modifier is only accessible within classes in the same package. A protected member is accessible within all classes in the same package and within subclasses in other packages