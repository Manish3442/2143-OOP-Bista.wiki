# Instantiation

## Definition
Instantiation in C++ refers to creating an instance (object) of a class using its constructor.

### Example: Instantiation in C++
```cpp
#include <iostream>
using namespace std;

class Car {
public:
    string brand;

    Car(string b) : brand(b) {}
    void display() {
        cout << "Brand: " << brand << endl;
    }
};

int main() {
    Car car1("Toyota"); // Instantiation
    car1.display();
    return 0;
}