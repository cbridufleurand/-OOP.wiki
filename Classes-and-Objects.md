# Classes and Objects

Classes and objects are the foundation of Object-Oriented Programming.

## Definition

A class is a blueprint for creating objects. An object is a real instance of a class.

## Why It Matters

Classes help organize code by grouping data and functions together. Objects let us create multiple versions of the same type of thing.

## Code Example

```cpp
#include <iostream>
using namespace std;

class Dog {
public:
    string name;

    void bark() {
        cout << name << " says woof!" << endl;
    }
};

int main() {
    Dog myDog;
    myDog.name = "Max";
    myDog.bark();

    return 0;
}
```

## Common Mistakes

- Confusing a class with an object.
- Forgetting to create an object before using class members.

## Related Concepts

- [Methods](Methods)
- [Encapsulation](Encapsulation)
- [Constructors and Destructors](Constructors-and-Destructors)

## Further Reading

- https://cplusplus.com/doc/tutorial/classes/