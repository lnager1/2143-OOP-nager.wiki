# Class Varibles
## Definition
Textbook: In object-oriented programming with classes, a class variable is any variable declared with the static modifier of which a single copy exists, regardless of how many instances of the class exist.
<br>
<br>
Intuitive: Class Varibles are varibles that exist only in one spot in memory and are accessed by all instances of a class.

## Code Example
``` c++
class base {
    //member varibles
    static count;
    //constructor
    base(){
        if(!count){
            count = 1;
        } else {
            count++;
        }
        std::cout << "number of bases: " << count << std::endl;
    }
}
```
## Better Understanding
Class Varibles are important because they allow us to store varibles that should be tracked by all instances of a class together. This can also be used to save memory on varibles that only need to be stored once and not for every instance of a class.

## Sources
[Wikipedia](https://en.wikipedia.org/wiki/Class_variable)