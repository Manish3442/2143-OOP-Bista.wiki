# Attributes / Properties

## Definition
Attributes (or properties) represent the state of an object.

### Example (C++)
```cpp
#include <iostream>
using namespace std;

class Person {
private:
    string name;
    int age;

public:
    // Getter
    string getName() const {
        return name;
    }

    // Setter
    void setName(string n) {
        name = n;
    }
};

int main() {
    Person p;
    p.setName("John Doe");
    cout << "Name: " << p.getName() << endl;
    return 0;
}
