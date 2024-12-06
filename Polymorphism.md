# Polymorphism
## Definition
Polymorphism allows methods to behave differently based on the object that calls them. In C++, it is implemented using function overloading, operator overloading, or virtual functions.

### Example: Polymorphism in C++
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void makeSound() {
        cout << "Generic animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void makeSound() override {
        cout << "Woof!" << endl;
    }
};

int main() {
    Animal* animal = new Dog();
    animal->makeSound(); // Outputs: Woof!
    delete animal;
    return 0;
}
