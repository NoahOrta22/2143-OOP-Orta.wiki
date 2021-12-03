## A05

- Name: Noah Orta
- Date: 11 Dec 2021
- Class: 2143 OOP

# Definitions


## Abstraction

> Formal Definition: Abstraction is used to hide background details or any unnecessary implementation about the data so that users only see the required information. It is one of the most important and essential features of object-oriented programming.
>
> Comprehension Example: When you put your clothes in the washer, you don't need to know how the machine washes your clothes. You only need to how how to put the detergent in and press a button. This is similar to abstraction because it presents a simple procedure for the user to follow with keeping everything else hidden. Anytime you see a simple interface covering a more complex system, you should think "abstraction".
>
> Simple definition: Interacting with a simple interface without knowing all the underlying implementation. 
```
Please insert the equation that you want to be solved: 
```


## Attributes / Properties

> Formal Definition:       Attributes allow the programmer to specify additional information to the compiler to enforce
>                          constraints(conditions), optimize certain pieces of code or do some specific code generation. In simple terms,
>                          an attribute acts as an annotation or a note to the compiler which provides additional information about the
>                          code for optimization purposes and enforcing certain conditions on it.
>
> Comprehension Example:   A detailed recipe for a dish. You are saying exactly how you want it to be made and what to expect, even though
>                          other ways would work too. 
>
> Simple Definition:       Putting your own constraints on code and telling it what to except. 

```cpp
int f(int i)[[expects:i > 0]]
{
    // Code
}

```

## Class

> Formal Definition: A class in C++ is the building block, that leads to Object-Oriented programming. It is a user-defined data type, which holds its own data members and member functions, which can be accessed and used by creating an instance of that class. A C++ class is like a blueprint for an object.
> 
> Comprehension Example: In a game all characters might are similar in a way because they aren't the same as say a car, building, or gun. So a programmer can make a data type for the characters since they will share a lot of the same traits. 
>
>Simple Definition: A dynamic data type made by a programmer. 

```cpp 
class A {
  private: 

  public:

    class A(){

    }
}
```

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

```cpp
class A {

}
class B {
  A a;     // a class A object created in class B
}
```

## Constructor

> Formal Definition: A special type of subroutine called to create an object. It prepares the new object for use, often accepting arguments that the constructor uses to set required member variables.
>
> Comprehension Example: Doing a warm up before a workout to get your body ready. 
>
> Simple Definition: A method that is ran when an instance of that class or struct is created. It has the same name as the class with no return type. It can also be overloaded.

```cpp
class A {
  public: 

  // The constructor for class A
  A() {
    cout << "Instance of "A" created\n";
  }
}
```


## Encapsulation

> Formal Definition: A mechanism of restricting the direct access to some components of an object, such that users cannot access state values for all of the variables of a particular object. Encapsulation can be used to hide both data members and data functions or methods associated with an instantiated class or object.
>
> Comprehension Example: Bagging up similar items at a grocery store; like putting cold food in a bag together or separating the eggs from the rest of the items since they're fragile. Also, going back to the Washer example in the Abstraction definition, it would be the act of making the washer experience simple. Another example would be telling a story to your parents and leaving certain details out so you don't get in trouble. 
>
> Simple Definition: Bundling up similar data and functions but also hiding data that does not need to be seen by the user. 

```cpp
class A {
  private:

  int x; 
  int y;  //these variables can't be accessed from outside of the class
  int z;

  public: 
}

```


## Friends

> Formal Definiton: A friend class can access private and protected members of other class in which it is declared as friend. It is sometimes useful to allow a particular class to access private members of other class.
> 
> Comprehension Example: "friends can access each others privates". 
> 
> Simple Definition: A class's friend can access their private data members and methods. But the other class also has to befriend the class for it to work the other way around. 

```cpp
class A {
  private:
  
    int x = 5;

  public: 

  friend class B;  // class B will have access to class A's privates
}

class B {
  ...
}
```


## Inheritance

> Formal Definiton: Inheritance makes it possible to create a new child class that inherits the attributes and methods of the original (parent) class. The term 'parent class' is also referred to as superclass or base class, while 'child classes' can also be referred to as subclasses or derived classes.
> 
> Comprehension Example: Genes being passed down to a parent's child. 
> 
> Simple Definition: Classes can inherit their parent class(es)'s member variable's and objects that are either public or protected. 

```cpp
class A {

}

// class B will inherit class A's public methods and data members
class B: public A{

}
```


## Instance Variable

> Formal Definition:  Instance variables are non-static variables and are declared in a class outside any method, constructor or block. 
>
> Comprehension Example: Everyone having a phone, but everyone having their own separate phone. 
> 
> Simple Definition: When a class is created the instance of that class has its own variables that store data which are separate from other instances of that class; unless the variable is static. 


```cpp
int main() {

  int x;    //
            // instance variables
  Point P;  //

}
```


## Member Variable

> Formal Definition: A variable that is associated with a specific object, and accessible for all its methods (member functions).
>
> Comprehension Example: The phone would be the member variable of the previous example. 
> 
> Simple Definition: A variable declared in a class. 

```cpp
class A {

  int num;       //
  string name;   //   examples of member variables
  char c;        //

}
```

## Method

> Formal Definition: A method is a programmed procedure that is defined as part of a class and included in any object of that class.
>
> Comprehension Example: The act of answering the phone in the previous examples since everyone (the objects) answers their phone (the method). 
>
> Simple Definition: A function declared in a class. 
```cpp

class Person {
  private: 

    int age = 20;

  public: 

    getAge() {
      return age;
    }
}

```

## Multiple Inheritance

> Formal Definition: The ability to inherit from more than one superclass in a single subclass.
>
> Comprehension Example: A child get both their mom's and dad's genes. 
>
> Simple Definition: A class that inherits from multiple classes. 
```cpp
class A {

}

class B {

}

class C: public A, public B {

}
```

## Object

> Formal Definition: An object is an element (or instance) of a class; objects have the behaviors of their class. The object is the actual component of programs, while the class specifies how instances are created and how they behave.
> 
> Comprehension Example: People are instances, or objects, or the Human Race. 
>
> Simple Definition: An instance of a class. 

```cpp
class Person {

}

int main() {

  Person dave;

} 
```


## Overloading

> Formal Definition: Function overloading or method overloading is the ability to create multiple functions of the same name with different implementations. Calls to an overloaded function will run a specific implementation of that function appropriate to the context of the call, allowing one function call to perform different tasks depending on context.
> 
> Comprehension Example: 
>
> Simple Definition: A function with different parameters than the one with the same name. 

```cpp
class Person {

  int age; 

  public: 

    Person() {
      age = 0;
    }
    Person(int a) {
      age = a; 
    }

}
```

## Polymorphism

> Formal Definition:      Polymorphism is the provision of a single interface, to entities of different types or the use of a single 
>                         symbol to represent multiple different types. The concept is borrowed from a principle in biology where an 
>                         organism or species can have many different forms or stages.
> 
> Comprehension Example:  Overloading or overriding functions.
> 
> Simple Definition:      The ability to handle multiple cases in different ways.

```cpp
    friend ofstream &operator<<(ofstream& out, const MyVector& vector) {

      node* temp = vector.head; //  pointer to traverse the list

      //  Printing out to the terminal
      out << "[";
      while(temp->next != nullptr) {
        out << temp->data << ", ";
        temp = temp->next;
      }
      out << temp->data << "]";

      return out;
    }
```

## Private 

> Formal Definition: Private is a keyword that specifies access level and provides programmers with some control over which variables and methods are hidden in a class. Variables and methods defined with the private keyword may be accessed only by other methods within the class and cannot be accessed by derived classes.
> 
> Comprehension Example: Imagine a family with a cookie jar, that they have out in their kitchen, with a secret false-bottom that only the parent knows about. When guests come over they can open the lid and grab a cookie, but only the parent can eat the best cookies at the bottom. 
> 
> Simple Definition: Member variables and methods can be defined as private in a class. This means that only methods inside of that class can access them.
```cpp
class A {
  private: 

    int x;   // can't be accessed outside of the class

}
```

## Protected

> Formal Definition: Only the current class and subclasses (and sometimes also same-package classes) of this class will have access to the field or method.
> 
> Comprehension Example: Using the last example in private, this time the children of the parent also know about the false bottom and can eat the cookies. 
> 
> Simple Definition: The same as private accept that derived classes have access to the protected methods and methods. 
```cpp
class A {
  protected: 

    int x;   // can't be accessed outside of the class unless it's a subclass

}
```

## Public 

> Formal Definition: Any class can refer to the field or call the method.
> 
> Comprehension Example: Using the cookie jar example from public and protected, it would be like there is no false bottom and everyone that walked into the house could get the good cookies too. 
> 
> Simple Definition: All member variables and methods can be accessed inside and outside of the class using an instance of the class. 
```cpp
class A {
  public: 

    int x;   // can be accessed anywhere

}
```

## Pure Virtual

> Formal Definition: A pure virtual function is a member function of base class whose only declaration is provided in base class and should be defined in derived class otherwise derived class also becomes abstract.
> 
> Comprehension Example: A parent buying something from Ikea then having their kid put it together. 
> 
> Simple Definition: When a method in a base class is set equal to zero. 
```cpp
class A {
  public:

    virtual int addNum() = 0;
}
class B {
public:

    virtual int addNum() {
      ...
    }
}
```

## Static Member

> Formal Definition: a variable that has been allocated "statically", meaning that its lifetime (or "extent") is the entire run of the program. This is in contrast to shorter-lived automatic variables, whose storage is stack allocated and deallocated on the call stack; and in contrast to objects, whose storage is dynamically allocated and deallocated in heap memory.
> 
> Comprehension Example: Friends playing on the same Minecraft server would be a example of a static member because what ever one player does in the world will affect everyones game. 
> 
> Simple Definition: An instance of a member variable that all instances of the class share. 
```cpp
class A {
  public: 
    
    static int x; 
}
```

## Static Method

> Formal Definition: A static method (or static function) is a method defined as a member of an object but is accessible directly from an API object's constructor, rather than from an object instance created via the constructor.
> 
> Comprehension Example: An example could be a workout plan that was made for trainer to teach their clients. And a random person, not > having exercise experience, uses that workout without a trainer. 
> 
> Simple Definition: A static method can be accessed by any class without having an instance of the class, containing the method, created. 
```cpp
class A {
  public:

    static int addNum() {
      ...
    }
}
```

## Virtual

> Formal Definition: A virtual function is a member function which is declared within a base class and is re-defined(Overridden) by a derived class. When you refer to a derived class object using a pointer or a reference to the base class, you can call a virtual function for that object and execute the derived class’s version of the function. Virtual functions ensure that the correct function is called for an object, regardless of the type of reference (or pointer) used for function call. They are mainly used to achieve Runtime polymorphism
> 
> Comprehension Example: Asking someone to punch you in the face. 
> 
> Simple Definition: The virtual keyword needs to be in front of methods that are going to be overridden and a pointer is traversing between the base class in derived classes. This will activate Runtime Polymorphism and is saying that the class method expects to be overridden. 

```cpp 
class A {
  public: 

    virtual void print() {
      ...
    }
}

class B: public A {
  public:

    void print() {
      ...
    }

}
```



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
https://www.techopedia.com/definition/24015/private
https://stackoverflow.com/questions/1020749/what-are-public-private-and-protected-in-object-oriented-programming
https://www.geeksforgeeks.org/difference-between-virtual-function-and-pure-virtual-function-in-c/
https://developer.mozilla.org/en-US/docs/Glossary/Static_method> 
https://www.geeksforgeeks.org/virtual-function-cpp/