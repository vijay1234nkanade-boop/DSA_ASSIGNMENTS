# Assignment 16: Set Representation Using Generalized Linked List (GLL) in C++

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct GNode {
    bool isAtom;
    string data;
    GNode* down;
    GNode* next;

    GNode(string val = "", bool atom = true) {
        isAtom = atom;
        data = val;
        down = next = nullptr;
    }
};

class GLL {
    GNode* head;

public:
    GLL() { head = nullptr; }

    GNode* create() {
        cout << "Enter element (use {} for empty list, -1 to end): ";
        string val;
        cin >> val;

        if (val == "-1") return nullptr;

        GNode* node = new GNode();

        if (val == "{") {
            node->isAtom = false;
            node->down = create();
        } else if (val == "}") {
            return nullptr;
        } else {
            node->isAtom = true;
            node->data = val;
        }

        node->next = create();
        return node;
    }

    void createGLL() {
        cout << "Start creating the Generalized Linked List:\n";
        head = create();
    }

    void display(GNode* node) {
        if (!node) return;
        cout << "{";
        while (node) {
            if (node->isAtom)
                cout << node->data;
            else
                display(node->down);
            if (node->next)
                cout << ", ";
            node = node->next;
        }
        cout << "}";
    }

    void displaySet() {
        cout << "Set Representation: ";
        display(head);
        cout << endl;
    }
};

int main() {
    GLL s;
    s.createGLL();
    s.displaySet();
    return 0;
}
```

## Sample Output
```
Start creating the Generalized Linked List:
Enter element (use {} for empty list, -1 to end): p
Enter element (use {} for empty list, -1 to end): q
Enter element (use {} for empty list, -1 to end): {
Enter element (use {} for empty list, -1 to end): r
Enter element (use {} for empty list, -1 to end): s
Enter element (use {} for empty list, -1 to end): t
Enter element (use {} for empty list, -1 to end): {}
Enter element (use {} for empty list, -1 to end): {u,v}
Enter element (use {} for empty list, -1 to end): w
Enter element (use {} for empty list, -1 to end): x
Enter element (use {} for empty list, -1 to end): -1
Enter element (use {} for empty list, -1 to end): -1

Set Representation: {p, q, {r, s, t, {}, {u, v}, w, x}}
```

## Pseudocode
- Define `GNode` with fields: `isAtom`, `data`, `down`, and `next`.  
- In `create()`:  
  - Take input; if `{`, create sublist recursively.  
  - If `}`, return to previous list.  
- `display()` recursively prints elements with proper `{}` formatting.  
- In `main()`, create and display the Generalized Linked List representing a set.
