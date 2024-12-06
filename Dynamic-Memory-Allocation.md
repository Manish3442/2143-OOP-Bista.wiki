# Dynamic Memory Allocation

## Definition
Dynamic memory allocation in C++ is used to allocate memory at runtime using operators like `new` and `delete`.

### Example: Dynamic Memory Allocation in C++
```cpp
#include <iostream>
using namespace std;

int main() {
    int* ptr = new int(10); // Dynamically allocate memory
    cout << "Value: " << *ptr << endl;

    delete ptr; // Free allocated memory
    return 0;
}