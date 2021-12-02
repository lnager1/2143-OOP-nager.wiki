# Instance Varible
## Definition
Textbook: In object-oriented programming with classes, an instance variable is a variable defined in a class (i.e. a member variable), for which each instantiated object of the class has a separate copy, or instance. An instance variable has similarities with a class variable,[1] but is non-static. An instance variable is a variable which is declared in a class but outside of constructors, methods, or blocks. Instance variables are created when an object is instantiated, and are accessible to all the constructors, methods, or blocks in the class. Access modifiers can be given to the instance variable.
<br>
<br>
Intuitive: An instance is the useable object created from a class. Where the class is the mold and the instance is the object made from that mold. The object can then be changed from there.

## Code Example
``` c++
class swordMold {
    std::string handle;
    swordMold(std::string handleIn = "wood"){
        std::cout << "I am a sword, my handle is made of " << handle << std::endl;
    }
}

int main(){
    swordMold crappy;
    SwordMold Fancy("gold");
}
/*
output
I am a sword, my handle is made of wood
I am a sword, my handle is made of gold
*/
```

## Sources
[Wikipedia](https://en.wikipedia.org/wiki/Instance_variable)