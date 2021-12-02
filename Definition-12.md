# Member Varible
## Definition
Textbook: In object-oriented programming, a member variable (sometimes called a member field) is a variable that is associated with a specific object, and accessible for all its methods (member functions).
<br>
<br>
Intuitive: Member varibles are varibles declared to be a member of a certain class or namespace.

## Code Example
``` c++
class dog {
    std::string bark;
    int hunger;
    int speed;
    int health;
    int shoesChewedToday;

    dog(std::string barkIn = "woof", int hunger = 0, int speed = 5, int health = 100, int shoesChewedTodayIn = 3){
        bark = barkIn;
        hunger = hungerIn;
        speed = speedIn;
        health = healthIn;
        shoesChewedToday = shoesChewedTodayIn;
    }
}
```
## Better Understanding
Member varibles are important because they allow us to put data together in objects with the methods that work on that data.

## Sources
[Wikipedia](https://en.wikipedia.org/wiki/Member_variable)