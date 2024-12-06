# Class Variable

## Definition
Class variables are shared among all instances of a class, also known as static members in C++.

### Example (C++)
```cpp
#include <iostream>
using namespace std;

class Counter {
private:
    static int count;

public:
    Counter() {
        count++;
    }
    static int getCount() {
        return count;
    }
};

int Counter::count = 0;

int main() {
    Counter obj1, obj2, obj3;
    cout << "Number of objects created: " << Counter::getCount() << endl;
    return 0;
}
