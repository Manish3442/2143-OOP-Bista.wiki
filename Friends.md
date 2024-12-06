# Friends

## Definition
In C++, `friend` functions or classes allow access to private and protected members of another class, breaking encapsulation for specific cooperative use cases.

### Example: Friend Function in C++
```cpp
#include <iostream>
using namespace std;

class Box {
private:
    double width;

public:
    Box(double w) : width(w) {}
    friend void printWidth(const Box& b);
};

void printWidth(const Box& b) {
    cout << "Width: " << b.width << endl;
}

int main() {
    Box b(10.5);
    printWidth(b);
    return 0;
}
