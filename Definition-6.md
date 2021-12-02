# Constructor
## Definition
Textbook: In class-based object-oriented programming, a constructor (abbreviation: ctor) is a special type of subroutine called to create an object. It prepares the new object for use, often accepting arguments that the constructor uses to set required member variables.

A constructor resembles an instance method, but it differs from a method in that it has no explicit return type, it is not implicitly inherited and it usually has different rules for scope modifiers. Constructors often have the same name as the declaring class. They have the task of initializing the object's data members and of establishing the invariant of the class, failing if the invariant is invalid. A properly written constructor leaves the resulting object in a valid state. Immutable objects must be initialized in a constructor.
<br>
<br>
Intuitive: A constructor is a function ran when a instance of a class is first being created in memory. This allows us to set the starting values for most or all of our member varibles.

## Code Example
``` c++
class base {
    //member varibles
    int count;
    std::string name;

    //this sets the starting values of our 2 member varibles
    base(int countIn, std::string nameIn = "greg"){
        count = countIn;
        name = nameIn;
    }
}
```

## Sources
[Wikipedia](https://en.wikipedia.org/wiki/Constructor_(object-oriented_programming))