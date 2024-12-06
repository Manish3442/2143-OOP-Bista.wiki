# Inheritance

## Definition
Inheritance is a mechanism where a derived class inherits attributes and methods from a base class, promoting code reuse.

### Example: Inheritance in C++
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    void eat() {
        cout << "This animal eats food." << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "Woof!" << endl;
    }
};

int main() {
    Dog d;
    d.eat();
    d.bark();
    return 0;
}
