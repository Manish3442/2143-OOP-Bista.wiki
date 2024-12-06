# Constructors and Destructors

## Definition
- **Constructor**: Initializes objects of a class.
- **Destructor**: Cleans up when an object goes out of scope.

### Example (C++)
```cpp
#include <iostream>
using namespace std;

class Example {
public:
    Example() {
        cout << "Constructor called!" << endl;
    }
    ~Example() {
        cout << "Destructor called!" << endl;
    }
};

int main() {
    Example obj;
    return 0;
}
