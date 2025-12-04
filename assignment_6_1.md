# Assignment 26: Patient Management System Using Queue (Linked List) in C++

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Node {
    string patientName;
    Node* next;
    Node(string name) : patientName(name), next(nullptr) {}
};

class ClinicQueue {
    Node* front;
    Node* rear;

public:
    ClinicQueue() : front(nullptr), rear(nullptr) {}

    void checkIn(string name) {
        Node* newNode = new Node(name);
        if (!rear) front = rear = newNode;
        else {
            rear->next = newNode;
            rear = newNode;
        }
        cout << name << " checked in successfully.\n";
    }

    void assignDoctor() {
        if (!front) {
            cout << "No patients waiting.\n";
            return;
        }
        cout << "Assigning Doctor to: " << front->patientName << "\n";
        Node* temp = front;
        front = front->next;
        if (!front) rear = nullptr;
        delete temp;
    }

    void displayQueue() {
        if (!front) {
            cout << "No patients currently waiting.\n";
            return;
        }
        cout << "Patients waiting: ";
        Node* temp = front;
        while (temp) {
            cout << temp->patientName;
            if (temp->next) cout << " -> ";
            temp = temp->next;
        }
        cout << "\n";
    }
};

int main() {
    ClinicQueue cq;
    int choice;
    string name;
    while (true) {
        cout << "\n1. Check-In Patient\n2. Assign Doctor\n3. Display Queue\n0. Exit\nEnter choice: ";
        cin >> choice;
        if (choice == 1) {
            cout << "Enter patient name: ";
            cin >> name;
            cq.checkIn(name);
        } else if (choice == 2) cq.assignDoctor();
        else if (choice == 3) cq.displayQueue();
        else if (choice == 0) break;
        else cout << "Invalid choice.\n";
    }
    return 0;
}
```

## Sample Output
```
1. Check-In Patient
2. Assign Doctor
3. Display Queue
0. Exit
Enter choice: 1
Enter patient name: Raj
Raj checked in successfully.
Enter choice: 1
Enter patient name: Neha
Neha checked in successfully.
Enter choice: 3
Patients waiting: Raj -> Neha
Enter choice: 2
Assigning Doctor to: Raj
Enter choice: 3
Patients waiting: Neha
Enter choice: 0
```

## Pseudocode
- Define Node with patient name and pointer.
- Maintain `front` and `rear` for queue.
- `checkIn(name)` → enqueue at rear.
- `assignDoctor()` → dequeue from front.
- `displayQueue()` → show patients from front to rear.
