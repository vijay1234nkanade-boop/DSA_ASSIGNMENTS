# Assignment 31: Binary Search Tree (BST) - Create, Insert, Delete, Levelwise Display

## Code (C++)
```cpp
#include <iostream>
#include <queue>
using namespace std;

struct Node {
    int data;
    Node* left;
    Node* right;
    Node(int val): data(val), left(nullptr), right(nullptr) {}
};

class BST {
    Node* root;

    Node* insert(Node* node, int val) {
        if (!node) return new Node(val);
        if (val < node->data) node->left = insert(node->left, val);
        else if (val > node->data) node->right = insert(node->right, val);
        return node;
    }

    Node* findMin(Node* node) {
        while (node && node->left) node = node->left;
        return node;
    }

    Node* remove(Node* node, int val) {
        if (!node) return node;
        if (val < node->data) node->left = remove(node->left, val);
        else if (val > node->data) node->right = remove(node->right, val);
        else {
            if (!node->left) {
                Node* temp = node->right;
                delete node;
                return temp;
            } else if (!node->right) {
                Node* temp = node->left;
                delete node;
                return temp;
            }
            Node* temp = findMin(node->right);
            node->data = temp->data;
            node->right = remove(node->right, temp->data);
        }
        return node;
    }

public:
    BST(): root(nullptr) {}

    void insert(int val) { root = insert(root, val); }
    void remove(int val) { root = remove(root, val); }

    void levelOrder() {
        if (!root) { cout << "Tree is empty\n"; return; }
        queue<Node*> q;
        q.push(root);
        while (!q.empty()) {
            Node* current = q.front(); q.pop();
            cout << current->data << " ";
            if (current->left) q.push(current->left);
            if (current->right) q.push(current->right);
        }
        cout << "\n";
    }
};

int main() {
    BST tree;
    int choice, val;
    while (true) {
        cout << "\n1. Insert\n2. Delete\n3. Levelwise Display\n0. Exit\nEnter choice: ";
        cin >> choice;
        if (choice == 1) {
            cout << "Enter value: ";
            cin >> val;
            tree.insert(val);
        } else if (choice == 2) {
            cout << "Enter value to delete: ";
            cin >> val;
            tree.remove(val);
        } else if (choice == 3) tree.levelOrder();
        else if (choice == 0) break;
    }
    return 0;
}
```

## Sample Output
```
1. Insert
2. Delete
3. Levelwise Display
0. Exit
Enter choice: 1
Enter value: 50
Enter choice: 1
Enter value: 30
Enter choice: 1
Enter value: 70
Enter choice: 3
50 30 70
Enter choice: 2
Enter value to delete: 30
Enter choice: 3
50 70
```

## Pseudocode
- Define Node with `data`, `left`, `right`.
- `insert()` inserts value based on BST rules.
- `remove()` finds and deletes node using in-order successor.
- `levelOrder()` displays all nodes level by level.
