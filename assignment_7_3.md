# Assignment 33: BST - Find Minimum and Maximum

## Code (C++)
```cpp
#include <iostream>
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

public:
    BST(): root(nullptr) {}
    void insert(int val) { root = insert(root, val); }

    int findMin() {
        Node* temp = root;
        if (!temp) throw runtime_error("Tree is empty");
        while (temp->left) temp = temp->left;
        return temp->data;
    }

    int findMax() {
        Node* temp = root;
        if (!temp) throw runtime_error("Tree is empty");
        while (temp->right) temp = temp->right;
        return temp->data;
    }
};

int main() {
    BST tree;
    int n, val;
    cout << "Enter number of nodes: ";
    cin >> n;
    for (int i = 0; i < n; i++) {
        cout << "Enter value: "; cin >> val;
        tree.insert(val);
    }
    cout << "Minimum: " << tree.findMin() << "\n";
    cout << "Maximum: " << tree.findMax() << "\n";
    return 0;
}
```

## Sample Output
```
Enter number of nodes: 5
Enter value: 50
Enter value: 20
Enter value: 70
Enter value: 10
Enter value: 90
Minimum: 10
Maximum: 90
```

## Pseudocode
- Traverse leftmost for min, rightmost for max.
- Handle empty tree case.
