# Assignment 28: Passenger Queue Management System in C++

## Code (C++)
```cpp
#include <iostream>
#include <queue>
#include <string>
using namespace std;

int main() {
    queue<string> passengers;
    int choice;
    string name;

    while (true) {
        cout << "\n1. Add Passenger\n2. Show Front Passenger\n3. Serve Passenger\n0. Exit\nEnter choice: ";
        cin >> choice;
        if (choice == 1) {
            cout << "Enter passenger name: ";
            cin >> name;
            passengers.push(name);
        } else if (choice == 2) {
            if (passengers.empty())
                cout << "No passengers waiting.\n";
            else
                cout << "Front Passenger: " << passengers.front() << "\n";
        } else if (choice == 3) {
            if (passengers.empty())
                cout << "No passengers to serve.\n";
            else {
                cout << "Serving Passenger: " << passengers.front() << "\n";
                passengers.pop();
            }
        } else if (choice == 0) break;
        else cout << "Invalid choice.\n";
    }

    cout << "\nNumber of passengers left: " << passengers.size() << "\n";
    return 0;
}
```

## Sample Output
```
1. Add Passenger
2. Show Front Passenger
3. Serve Passenger
0. Exit
Enter choice: 1
Enter passenger name: Arya
Enter choice: 1
Enter passenger name: Ravi
Enter choice: 2
Front Passenger: Arya
Enter choice: 3
Serving Passenger: Arya
Enter choice: 0
Number of passengers left: 1
```

## Pseudocode
- Use STL queue to store passengers.
- `push()` → add passenger at rear.
- `front()` → show passenger to be served.
- `pop()` → remove served passenger.
- On exit, display remaining passengers.
