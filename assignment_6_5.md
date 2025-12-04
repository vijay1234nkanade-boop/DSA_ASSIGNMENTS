# Assignment 30: Call Center Queue Management Using Linked List in C++

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Node {
    string customer;
    Node* next;
    Node(string c): customer(c), next(nullptr) {}
};

class CallQueue {
    Node* front;
    Node* rear;
public:
    CallQueue(): front(nullptr), rear(nullptr) {}

    void enqueue(string name) {
        Node* n = new Node(name);
        if (!rear) front = rear = n;
        else {
            rear->next = n;
            rear = n;
        }
        cout << name << " call added to the queue.\n";
    }

    void dequeue() {
        if (!front) {
            cout << "No calls to serve.\n";
            return;
        }
        cout << "Serving call from: " << front->customer << "\n";
        Node* temp = front;
        front = front->next;
        if (!front) rear = nullptr;
        delete temp;
    }

    void display() {
        if (!front) { cout << "No calls in queue.\n"; return; }
        cout << "Current calls: ";
        Node* temp = front;
        while (temp) {
            cout << temp->customer;
            if (temp->next) cout << " -> ";
            temp = temp->next;
        }
        cout << "\n";
    }
};

int main() {
    CallQueue cq;
    int choice;
    string name;
    while (true) {
        cout << "\n1. New Call\n2. Serve Call\n3. Display Calls\n0. Exit\nEnter choice: ";
        cin >> choice;
        if (choice == 1) {
            cout << "Enter customer name: ";
            cin >> name;
            cq.enqueue(name);
        } else if (choice == 2) cq.dequeue();
        else if (choice == 3) cq.display();
        else if (choice == 0) break;
        else cout << "Invalid choice.\n";
    }
    return 0;
}
```

## Sample Output
```
1. New Call
2. Serve Call
3. Display Calls
0. Exit
Enter choice: 1
Enter customer name: Priya
Priya call added to the queue.
Enter choice: 1
Enter customer name: Aman
Aman call added to the queue.
Enter choice: 3
Current calls: Priya -> Aman
Enter choice: 2
Serving call from: Priya
Enter choice: 3
Current calls: Aman
```

## Pseudocode
- Define Node with `customer` and `next`.
- Maintain `front` and `rear`.
- `enqueue(name)` → add new call to rear.
- `dequeue()` → remove call from front.
- `display()` → list all waiting calls.
