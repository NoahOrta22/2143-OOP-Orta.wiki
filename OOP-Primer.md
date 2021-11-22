## A05

- Name: Noah Orta
- Date: 11 Dec 2021
- Class: 2143 OOP

# Definitions


## Abstraction

> Formal Definition: Abstraction is used to hide background details or any unnecessary implementation about the data so that users only see the required information. It is one of the most important and essential features of object-oriented programming.
>
> Comprehension Example: When you put your clothes in the washer, you don't need to know how the machine washes your clothes. You only need to how how to put the detergent in and press a button. This is similar to abstraction because it presents a simple procedure for the user to follow with keeping everything else hidden. 
>
> Simple definition: Interacting with a simple interface without knowing all the underlying implementation. 

## Attributes / Properties

> Formal Definition: Attributes allow the programmer to specify additional information to the compiler to enforce constraints(conditions), optimize certain pieces of code or do some specific code generation. In simple terms, an attribute acts as an annotation or a note to the compiler which provides additional information about the code for optimization purposes and enforcing certain conditions on it.
>
> Comprehension Example: A detailed recipe for a dish. You are saying exactly how you want it to be made and what to expect, even though other ways would work too. 
>
> Simple Definition: Putting your own constraints on code and telling it what to except. 

## Class

> Formal Definition: A class in C++ is the building block, that leads to Object-Oriented programming. It is a user-defined data type, which holds its own data members and member functions, which can be accessed and used by creating an instance of that class. A C++ class is like a blueprint for an object.
> 
> Comprehension Example: In a game all characters might are similar in a way because they aren't the same as say a car, building, or gun. So a programmer can make a data type for the characters since they will share a lot of the same traits. 
>
>Simple Definition: A dynamic data type made by a programmer. 


## Class Variable

> Formal Definition:
>
> Comprehension Example: 
>
> Simple Definition: Also known as a member variable, a class variable is a variable that is initialized in that class. Usually they are private are have setters and getters to access them from outside of the class
>
><img src="https://media.geeksforgeeks.org/wp-content/cdn-uploads/Classes-and-Objects-in-C.png" width=500>


## Composition 

> Formal Definition: A way to combine objects or data types into more complex ones.
> 
> Comprehension Example: Having a point class with X and Y coordinates, then having a line class made up of pointer objects. And to take it a step further you could have a rectangle class with line objects. For this example it would be much more useful to use composition rather than inheritance because you are taking full advantage of the objects capabilities. 
> 
> Simple Definition: Using an instance of a different object or objects inside of your class to build upon what you already have. 


## Constructor

> Formal Definition: A special type of subroutine called to create an object. It prepares the new object for use, often accepting arguments that the constructor uses to set required member variables.
>
> Comprehension Example: Doing a warm up before a workout to get your body ready. 
>
> Simple Definition: A method that is ran when an instance of that class or struct is created. It has the same name as the class with no return type. It can also be overloaded.


## Encapsulation

> Formal Definition: A mechanism of restricting the direct access to some components of an object, such that users cannot access state values for all of the variables of a particular object. Encapsulation can be used to hide both data members and data functions or methods associated with an instantiated class or object.
>
> Comprehension Example: Bagging up similar items at a grocery store; like putting cold food in a bag together or separating the eggs from the rest of the items since they're fragile. Also, going back to the Washer example in the Abstraction definition, it would be the act of making the washer experience simple. Another example would be telling a story to your parents and leaving certain details out so you don't get in trouble. 
>
> Simple Definition: Bundling up similar data and functions but also hiding data that does not need to be seen by the user. 


## Friends

> Formal Definiton: A friend class can access private and protected members of other class in which it is declared as friend. It is sometimes useful to allow a particular class to access private members of other class.
> 
> Comprehension Example:  ... in the words of Griffin ... "friends can access each others privates". 
> 
> Simple Definition: A class's friend can access their private data members and methods. But the other class also has to befriend the class for it to work the other way around. 


## Inheritance

> Formal Definiton: Inheritance makes it possible to create a new child class that inherits the attributes and methods of the original (parent) class. The term 'parent class' is also referred to as superclass or base class, while 'child classes' can also be referred to as subclasses or derived classes.
> 
> Comprehension Example: Genes being passed down to a parent's child. 
> 
> Simple Definition: Classes can inherit their parent class(es)'s member variable's and objects that are either public or protected. 


## Instance Variable

> Formal Definition:  Instance variables are non-static variables and are declared in a class outside any method, constructor or block. 
>
> Comprehension Example: Everyone having a phone, but everyone having their own separate phone. 
> 
> Simple Definition: When a class is created the instance of that class has its own variables that store data which are separate from other instances of that class; unless the variable is static. 


## Member Variable

> Formal Definition: A variable that is associated with a specific object, and accessible for all its methods (member functions).
>
> Comprehension Example: The phone would be the member variable of the previous example. 
> 
> Simple Definition: A variable declared in a class. 


## Method

> Formal Definition: A method is a programmed procedure that is defined as part of a class and included in any object of that class.
>
> Comprehension Example: The act of answering the phone in the previous examples since everyone (the objects) answers their phone (the method). 
>
> Simple Definition: A function declared in a class. 


## Multiple Inheritance

> Formal Definition: The ability to inherit from more than one superclass in a single subclass.
>
> Comprehension Example: A child get both their mom's and dad's genes. 
>
> Simple Definition: A class that inherits from multiple classes. 


## Object

> Formal Definition: An object is an element (or instance) of a class; objects have the behaviors of their class. The object is the actual component of programs, while the class specifies how instances are created and how they behave.
> 
> Comprehension Example: People are instances, or objects, or the Human Race. 
>
> Simple Definition: An instance of a class. 


## Overloading

> Formal Definition: Function overloading or method overloading is the ability to create multiple functions of the same name with different implementations. Calls to an overloaded function will run a specific implementation of that function appropriate to the context of the call, allowing one function call to perform different tasks depending on context.
> 
> Comprehension Example: 
>
> Simple Definition: A function with different parameters than the one with the same name. 


## Polymorphism

> Formal Definition:      Polymorphism is the provision of a single interface, to entities of different types or the use of a single 
>                         symbol to represent multiple different types. The concept is borrowed from a principle in biology where an 
>                         organism or species can have many different forms or stages.
> 
> Comprehension Example:  Overloading or overriding functions.
> 
> Simple Definition:      The ability to handle multiple cases in different ways.


## Private 

> Formal Definition: 
> 
> Comprehension Example: 
> 
> Simple Definition: 




#### Citations for definitions
https://www.educative.io/edpresso/what-is-abstraction-in-programming
https://www.geeksforgeeks.org/attributes-in-c/
https://www.geeksforgeeks.org/c-classes-and-objects/
https://en.wikipedia.org/wiki/Object_composition
https://en.wikipedia.org/wiki/Constructor_(object-oriented_programming)
https://www.geeksforgeeks.org/friend-class-function-cpp/
https://isaaccomputerscience.org/concepts/prog_oop_inheritance_polymorphism?examBoard=all&stage=all
https://www.geeksforgeeks.org/variables-in-c/
https://en.wikipedia.org/wiki/Member_variable
https://whatis.techtarget.com/definition/method
https://www.definitions.net/definition/multiple+inheritance
https://caml.inria.fr/pub/docs/oreilly-book/html/book-ora140.html