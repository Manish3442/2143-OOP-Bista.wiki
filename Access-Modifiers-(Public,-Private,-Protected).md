## Definition
Access modifiers control the accessibility of class members.

- **Public**: Accessible from anywhere.
- **Private**: Accessible only within the class.
- **Protected**: Accessible within the class and derived classes.

### Example (C++)
```cpp
#include <iostream>
using namespace std;

class Example {
private:
    int privateVar = 1;

protected:
    int protectedVar = 2;

public:
    int publicVar = 3;

    void show() {
        cout << "Private: " << privateVar << ", Protected: " << protectedVar << ", Public: " << publicVar << endl;
    }
};

class Derived : public Example {
public:
    void showProtected() {
        cout << "Protected: " << protectedVar << endl; // Accessible
    }
};

int main() {
    Example obj;
    obj.show();
    // obj.privateVar; // Error
    // obj.protectedVar; // Error
    obj.publicVar = 10; // Allowed
    cout << "Public: " << obj.publicVar << endl;

    Derived d;
    d.showProtected();
    return 0;
}