# Method
## Definition
Textbook: A method in object-oriented programming (OOP) is a procedure associated with a message and an object. An object consists of data and behavior; these comprise an interface, which specifies how the object may be utilized by any of its various consumers.
<br>
<br>
Intuitive: A Method is a function that is stored within a class object and only access from or through the class.

## Code Example
``` c++
class Example {
    int data;
    //this shares the class name and is this a constructor and not a method
    Example(){
        data = 5;
    }
    //these are functions within this class and thus are methods
    int getData(){
        return data;
    }
    void setData(int newNum){
        data = newNum;
    }
}
```
## Diagram
![Method breakdown](https://i.pinimg.com/originals/1f/42/c5/1f42c50d50efe01d90c4202a42ef39d7.gif)
## Better Understanding
Methods are important because they allow us to create function designed to only work on the data within an object.

## Sources
[Wikipedia](https://en.wikipedia.org/wiki/Method_(computer_programming))