# Assignment 18: Implement Bubble Sort Using Doubly Linked List in C++

## Code (C++)
```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* prev;
    Node* next;
};

class DoublyLinkedList {
    Node* head;
public:
    DoublyLinkedList() { head = nullptr; }

    void insert(int val) {
        Node* newNode = new Node{val, nullptr, nullptr};
        if (!head)
            head = newNode;
        else {
            Node* temp = head;
            while (temp->next) temp = temp->next;
            temp->next = newNode;
            newNode->prev = temp;
        }
    }

    void display() {
        Node* temp = head;
        while (temp) {
            cout << temp->data << " ";
            temp = temp->next;
        }
        cout << endl;
    }

    void bubbleSort() {
        if (!head) return;
        bool swapped;
        Node* ptr;
        do {
            swapped = false;
            ptr = head;
            while (ptr->next) {
                if (ptr->data > ptr->next->data) {
                    swap(ptr->data, ptr->next->data);
                    swapped = true;
                }
                ptr = ptr->next;
            }
        } while (swapped);
    }
};

int main() {
    DoublyLinkedList dll;
    int n, val;
    cout << "Enter number of elements: ";
    cin >> n;
    for (int i = 0; i < n; i++) {
        cout << "Enter value: ";
        cin >> val;
        dll.insert(val);
    }

    cout << "Before Sorting: ";
    dll.display();

    dll.bubbleSort();

    cout << "After Bubble Sort: ";
    dll.display();
    return 0;
}
```

## Sample Output
```
Enter number of elements: 5
Enter value: 9
Enter value: 3
Enter value: 7
Enter value: 1
Enter value: 5
Before Sorting: 9 3 7 1 5
After Bubble Sort: 1 3 5 7 9
```

## Pseudocode
- Create doubly linked list.  
- Traverse repeatedly:  
  - Compare adjacent nodes, swap if needed.  
- Continue until no swaps occur.
