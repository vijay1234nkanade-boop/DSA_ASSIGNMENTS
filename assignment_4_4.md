# Assignment 19: Doubly Linked List Operations (Insert & Delete) in C++

## Code (C++)
```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* prev;
    Node* next;
};

class DLL {
    Node* head;
public:
    DLL() { head = nullptr; }

    void insertAtBeginning(int val) {
        Node* newNode = new Node{val, nullptr, head};
        if (head) head->prev = newNode;
        head = newNode;
    }

    void insertAtEnd(int val) {
        Node* newNode = new Node{val, nullptr, nullptr};
        if (!head) head = newNode;
        else {
            Node* temp = head;
            while (temp->next) temp = temp->next;
            temp->next = newNode;
            newNode->prev = temp;
        }
    }

    void deleteFromBeginning() {
        if (!head) return;
        Node* temp = head;
        head = head->next;
        if (head) head->prev = nullptr;
        delete temp;
    }

    void deleteFromEnd() {
        if (!head) return;
        Node* temp = head;
        while (temp->next) temp = temp->next;
        if (temp->prev) temp->prev->next = nullptr;
        else head = nullptr;
        delete temp;
    }

    void display() {
        Node* temp = head;
        while (temp) {
            cout << temp->data << " ";
            temp = temp->next;
        }
        cout << endl;
    }
};

int main() {
    DLL list;
    list.insertAtEnd(10);
    list.insertAtBeginning(5);
    list.insertAtEnd(20);
    cout << "List after insertion: ";
    list.display();

    list.deleteFromBeginning();
    cout << "After deleting first: ";
    list.display();

    list.deleteFromEnd();
    cout << "After deleting last: ";
    list.display();
    return 0;
}
```

## Sample Output
```
List after insertion: 5 10 20
After deleting first: 10 20
After deleting last: 10
```

## Pseudocode
- Insert nodes at start or end as needed.  
- Delete nodes from start or end with pointer adjustments.  
- Display list from head to end.
