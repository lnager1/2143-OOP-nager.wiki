# Friend
## Definition
Textbook: <br>
Class: A friend class in C++ can access the private and protected members of the class in which it is declared as a friend.[1] A significant use of a friend class is for a part of a data structure, represented by a class, to provide access to the main class representing that data structure.<br>
Function: In object-oriented programming, a friend function, that is a "friend" of a given class, is a function that is given the same access as methods to private and protected data.
A friend function is declared by the class that is granting access, so friend functions are part of the class interface, like methods.
<br>
<br>
Intuitive: The friend keyword is used to give access to something as though it were part of the class but while being defined and uaseable outside of the class. This can be done on both classes and functions.

## Code Example
``` c++
    void increment(){
        count++;
    }
    class counter {
        friend increment();
        public:
        counter(){
            count = 0;
        }
        add(int amount){
            for(int i = 0; i < amount; i++){
                //can access private members because it is a friend
                increment();
            }
        }
        private:
        int count;
    }
```

## Sources
[Wikipedia - class](https://en.wikipedia.org/wiki/Friend_class)<br>
[Wikipedia - function](https://en.wikipedia.org/wiki/Friend_function)