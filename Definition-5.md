# Composition
## Definition
Textbook: Composition is one of the fundamental concepts in object-oriented programming. It describes a class that references one or more objects of other classes in instance variables. This allows you to model a has-a association between objects.
<br>
<br>
Intuitive: Composition is when one data structures has other data structures within it. This is modeled as a has-a relationship.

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

//Player has a hand of size 7
class Player {
    playingCard hand[7];
}
```
## Diagram
![Bank has 3 employees](https://media.geeksforgeeks.org/wp-content/uploads/Aggre.png)
## Better Understanding
Composition is important because it allows us to understand how to better make use of class abstraction. It allows us to have better understand how we can us complex data structures stacked together to make bigger and more complex sections of code while not getting overwhelmed. 

## Sources
[stackify](https://stackify.com/oop-concepts-composition/)