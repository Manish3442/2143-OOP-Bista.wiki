# Multiple Inheritance

## Definition
Multiple inheritance allows a class to inherit from more than one base class.

### Example: Multiple Inheritance in C++
```cpp
#include <iostream>
using namespace std;

class Base1 {
public:
    void displayBase1() {
        cout << "Base1 function called" << endl;
    }
};

class Base2 {
public:
    void displayBase2() {
        cout << "Base2 function called" << endl;
    }
};

class Derived : public Base1, public Base2 {};

int main() {
    Derived obj;
    obj.displayBase1();
    obj.displayBase2();
    return 0;
}