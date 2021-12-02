# Multiple Inheritance
## Definition
Textbook: Multiple inheritance is a feature of some object-oriented computer programming languages in which an object or class can inherit features from more than one parent object or parent class. It is distinct from single inheritance, where an object or class may only inherit from one particular object or class.
<br>
<br>
Intuitive: Multiple inheritance is where a single child class can have mutliple parent classes.

## Code Example
``` c++
class dad {
    int jokes;
    dad(){
        jokes = MAX_INT;
    }
}
class mom {
    std::string food;
    dad(){
        food = "mac-n-cheese";
    }
}
class child: mom, dad {
    dad(){
        jokes = 5;
        food = "None";
    }
}
```
## Diagram
![Normal multiple](https://media.geeksforgeeks.org/wp-content/uploads/20191222084630/multipleinh.png)
![Diamond inheritance problem](https://media.geeksforgeeks.org/wp-content/uploads/diamondproblem.png)
## Better Understanding
Multiple Inheritance is important because there are languages and times where we will want to inherit from multiple sources keeping in mind the limits of the diamond inheritance problem. The diamond inheritance problem only shows up when 2 parents classes being pulled from then further up the tree have a common parent. An example of this is show above.

## Sources
[Wikipedia](https://en.wikipedia.org/wiki/Multiple_inheritance#:~:text=Multiple%20inheritance%20is%20a%20feature,one%20particular%20object%20or%20class.)