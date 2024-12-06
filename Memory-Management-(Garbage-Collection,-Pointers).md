# Memory Management

## Definition
Memory management in C++ involves manually allocating and deallocating memory using pointers. C++ does not have built-in garbage collection like some other languages.

### Example: Memory Management in C++
```cpp
#include <iostream>
using namespace std;

int main() {
    int* ptr = new int(10); // Dynamically allocate memory
    cout << "Value: " << *ptr << endl;

    delete ptr; // Free the allocated memory
    ptr = nullptr;

    return 0;
}
