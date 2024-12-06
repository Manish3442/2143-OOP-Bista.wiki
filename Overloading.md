# Overloading

## Definition
Overloading allows multiple methods or operators to have the same name but different parameter types or numbers.

### Example: Function Overloading in C++
```cpp
#include <iostream>
using namespace std;

class Print {
public:
    void display(int x) {
        cout << "Integer: " << x << endl;
    }

    void display(double x) {
        cout << "Double: " << x << endl;
    }
};

int main() {
    Print printer;
    printer.display(10);
    printer.display(3.14);
    return 0;
}