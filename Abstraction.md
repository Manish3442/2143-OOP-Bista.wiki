## Definition
Abstraction is the process of hiding implementation details and exposing only the necessary functionality.

## Example: Abstraction in C++
```cpp
#include <iostream>
using namespace std;

// Abstract base class
class Shape {
public:
    virtual double area() = 0; // Pure virtual function
};

class Circle : public Shape {
private:
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() override {
        return 3.14 * radius * radius;
    }
};

int main() {
    Circle myCircle(5.0);
    cout << "Area: " << myCircle.area() << endl;
    return 0;
}