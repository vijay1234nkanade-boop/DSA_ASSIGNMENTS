# Assignment 20: Front and Back Split of Singly Linked List in C++

## Code (C++)
```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

class LinkedList {
    Node* head;
public:
    LinkedList() { head = nullptr; }

    void insert(int val) {
        Node* newNode = new Node{val, nullptr};
        if (!head) head = newNode;
        else {
            Node* temp = head;
            while (temp->next) temp = temp->next;
            temp->next = newNode;
        }
    }

    void display(Node* node) {
        while (node) {
            cout << node->data << " ";
            node = node->next;
        }
        cout << endl;
    }

    void frontBackSplit(Node*& front, Node*& back) {
        if (!head || !head->next) {
            front = head;
            back = nullptr;
            return;
        }

        Node* slow = head;
        Node* fast = head->next;

        while (fast) {
            fast = fast->next;
            if (fast) {
                slow = slow->next;
                fast = fast->next;
            }
        }

        front = head;
        back = slow->next;
        slow->next = nullptr;
    }

    Node* getHead() { return head; }
};

int main() {
    LinkedList list;
    int n, val;
    cout << "Enter number of elements: ";
    cin >> n;
    for (int i = 0; i < n; i++) {
        cout << "Enter value: ";
        cin >> val;
        list.insert(val);
    }

    Node *front = nullptr, *back = nullptr;
    list.frontBackSplit(front, back);

    cout << "Front List: ";
    list.display(front);
    cout << "Back List: ";
    list.display(back);
    return 0;
}
```

## Sample Output
```
Enter number of elements: 5
Enter value: 2
Enter value: 3
Enter value: 5
Enter value: 7
Enter value: 11
Front List: 2 3 5
Back List: 7 11
```

## Pseudocode
- Use fast & slow pointer method.  
- Move fast two steps, slow one step.  
- Split at slow pointer position.  
- Handle edge cases when size < 2.
