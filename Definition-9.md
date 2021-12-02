# Inheritance
## Definition
Textbook: In object-oriented programming, inheritance is the mechanism of basing an object or class upon another object (prototype-based inheritance) or class (class-based inheritance), retaining similar implementation. Also defined as deriving new classes (sub classes) from existing ones such as super class or base class and then forming them into a hierarchy of classes. In most class-based object-oriented languages, an object created through inheritance, a "child object", acquires all the properties and behaviors of the "parent object" , with the exception of: constructors, destructor, overloaded operators and friend functions of the base class. Inheritance allows programmers to create classes that are built upon existing classes,[1] to specify a new implementation while maintaining the same behaviors (realizing an interface), to reuse code and to independently extend original software via public classes and interfaces. 
<br>
<br>
Intuitive: Inheritance is reuse of code that has a similar base to the parent class but may extend or modify that similar code.

## Code Example
``` c++
 class animal {
     std::string noise;
     animal(){
         noise = "noise";
     }
     void speak(){
         std::cout << "I make " + noise + "!\n";
     }
 }
 
 class Dog {
     Dog(){
         noise = "bark";
     }
 }
  class Cat {
     Cat(){
         noise = "meow";
     }
 }

 int main(){
     Animal instance1;
     Dog dog1;
     Cat cat1;

     instance1.speak();
     dog1.speak();
     cat1.speak();
 }
 /* output
 I make noise!
 I make bark!
 I make meow!
 */
```
## Diagram
![Inheritance diagram](https://isaaccomputerscience.org/api/v2.19.0/api/images/content/computer_science/programming_paradigms/object_oriented_programming/figures/Isaac_Computer_Science_OOP_Project_V6_Artboard%2017.svg)
## Better Understanding
Inheritance is important because it allows for the rapid development of many related classes and the reuse of code.

## Sources
[Wikipedia](https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming))