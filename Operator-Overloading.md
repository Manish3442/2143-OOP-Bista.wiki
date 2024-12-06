# Operator Overloading

## Definition
Operator overloading allows you to redefine the behavior of operators for user-defined types.

### Example: Operator Overloading in C++
```cpp
#include <iostream>
using namespace std;

class Complex {
private:
    double real, imag;

public:
    Complex(double r, double i) : real(r), imag(i) {}

    Complex operator+(const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }

    void display() const {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() {
    Complex c1(2.3, 4.5), c2(1.4, 3.6);
    Complex c3 = c1 + c2;
    c3.display();
    return 0;
}