# Assignment 21: Stock Price Tracker Using Stack (Linked List) in C++

## Code (C++)
```cpp
#include <iostream>
#include <limits>
using namespace std;

struct Node {
    int price;
    Node* next;
    Node(int p): price(p), next(nullptr) {}
};

class PriceStack {
    Node* topNode;
public:
    PriceStack(): topNode(nullptr) {}

    void record(int price) {
        Node* n = new Node(price);
        n->next = topNode;
        topNode = n;
    }

    bool isEmpty() const {
        return topNode == nullptr;
    }

    int latest() const {
        if (isEmpty()) {
            throw runtime_error("No prices recorded");
        }
        return topNode->price;
    }

    int remove() {
        if (isEmpty()) {
            throw runtime_error("No prices to remove");
        }
        Node* n = topNode;
        int val = n->price;
        topNode = topNode->next;
        delete n;
        return val;
    }

    void display() const {
        cout << "Stack (top -> bottom): ";
        Node* cur = topNode;
        if (!cur) { cout << "[empty]\n"; return; }
        while (cur) { cout << cur->price;
            if (cur->next) cout << " -> ";
            cur = cur->next;
        }
        cout << "\n";
    }
};

int main() {
    PriceStack s;
    int choice;
    while (true) {
        cout << "\n1. record(price)\n2. remove()\n3. latest()\n4. isEmpty()\n5. display()\n0. exit\nEnter choice: ";
        if (!(cin >> choice)) return 0;
        try {
            if (choice == 1) {
                int p; cout << "Enter price: "; cin >> p; s.record(p);
            } else if (choice == 2) {
                cout << "Removed: " << s.remove() << "\n";
            } else if (choice == 3) {
                cout << "Latest: " << s.latest() << "\n";
            } else if (choice == 4) {
                cout << (s.isEmpty() ? "true" : "false") << "\n";
            } else if (choice == 5) {
                s.display();
            } else if (choice == 0) break;
            else cout << "Invalid choice\n";
        } catch(const exception& e) {
            cout << "Error: " << e.what() << "\n";
        }
    }
    return 0;
}
```

## Sample Output
```
1. record(price)
2. remove()
3. latest()
4. isEmpty()
5. display()
0. exit
Enter choice: 1
Enter price: 120
Enter choice: 1
Enter price: 122
Enter choice: 3
Latest: 122
Enter choice: 5
Stack (top -> bottom): 122 -> 120
Enter choice: 2
Removed: 122
Enter choice: 4
false
Enter choice: 2
Removed: 120
Enter choice: 4
true
Enter choice: 0
```

## Pseudocode
- Define `Node(price,next)`; maintain `topNode` pointer.
- `record(p)`: create node, link to top, move `topNode`.
- `remove()`: if empty throw; pop node and return price.
- `latest()`: if empty throw; return `topNode->price`.
- `isEmpty()`: return `topNode == nullptr`.
- Menu-driven `main()` demonstrating all operations and display.
