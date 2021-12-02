# Overloading
## Definition
Textbook: In some programming languages, function overloading or method overloading is the ability to create multiple functions of the same name with different implementations. Calls to an overloaded function will run a specific implementation of that function appropriate to the context of the call, allowing one function call to perform different tasks depending on context.
<br>
<br>
Intuitive: Overloading is creating a function or method with the same name as another but where the signature is diffrent.

## Code Example
``` c++
std::string cut(std::string message, int pos){
    std::string result = "";
    for(int i = pos; i < message.length; i++){
        result += message[i];
    }
    return result;
}
int cut(double num){
    return int(num);
}
```
## Better Understanding
Overloading is important because it can be used to create function that work in similar way or on similar ideas but diffrent types or setups.

## Sources
[Wikipedia](https://en.wikipedia.org/wiki/Function_overloading)