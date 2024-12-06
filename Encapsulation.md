# Encapsulation

## Definition
Encapsulation restricts access to certain components of an object and bundles the data with the methods that operate on that data.

### Example: Encapsulation in C++
```cpp
#include <iostream>
using namespace std;

class Account {
private:
    double balance;

public:
    Account(double initialBalance) {
        if (initialBalance >= 0) balance = initialBalance;
        else balance = 0;
    }

    void deposit(double amount) {
        if (amount > 0) balance += amount;
    }

    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) balance -= amount;
    }

    double getBalance() const {
        return balance;
    }
};

int main() {
    Account acc(100);
    acc.deposit(50);
    acc.withdraw(30);
    cout << "Balance: " << acc.getBalance() << endl;
    return 0;
}
