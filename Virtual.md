# Virtual

## Definition
The `virtual` keyword in C++ allows methods in a base class to be overridden in a derived class, enabling polymorphism.

### Example: Virtual Function in C++
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void sound() {
        cout << "Animal makes a sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Dog barks" << endl;
    }
};

int main() {
    Animal* animal = new Dog();
    animal->sound(); // Outputs: Dog barks
    delete animal;
    return 0;
}
