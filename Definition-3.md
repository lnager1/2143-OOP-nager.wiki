# Class
## definition
Textbook: In object-oriented programming, a class is an extensible program-code-template for creating objects, providing initial values for state (member variables) and implementations of behavior (member functions or methods).
<br>
<br>
Intuitive: Classes are a way of grouping together variables/data and the funtions that modify or interact with that data.

## Code Example
``` c++
    class playingCard {
        char suit;
        char type;
        //note if not red then black
        bool red;
        //defaulted constructor
        playingCard(char suitIn = 'D', char typeIn = '7', bool redIn = false){
            suit = suitIn;
            type = typeIn;
            red = redIn;
        }
    }
```
## Better Understanding
Classes are important because they allow us to encapsulate code with the methods that work on it. This makes it so problems and projects can be broken into abstract parts where we only need to know what section of the problem or project that class and handeling how to interface it into other parts of the project.

## sources
[Wikipedia](https://en.wikipedia.org/wiki/Class_(computer_programming))