# Assignment 32: BST Operations - Count Nodes, Height, Mirror Image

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

    int count(Node* node) {
        if (!node) return 0;
        return 1 + count(node->left) + count(node->right);
    }

    int height(Node* node) {
        if (!node) return 0;
        return 1 + max(height(node->left), height(node->right));
    }

    void mirror(Node* node) {
        if (!node) return;
        mirror(node->left);
        mirror(node->right);
        swap(node->left, node->right);
    }

    void inorder(Node* node) {
        if (!node) return;
        inorder(node->left);
        cout << node->data << " ";
        inorder(node->right);
    }

public:
    BST(): root(nullptr) {}

    void insert(int val) { root = insert(root, val); }
    void display() { inorder(root); cout << "\n"; }
    void countNodes() { cout << "Total nodes: " << count(root) << "\n"; }
    void computeHeight() { cout << "Height of tree: " << height(root) << "\n"; }
    void mirrorImage() { mirror(root); }
};

int main() {
    BST tree;
    int choice, val;
    while (true) {
        cout << "\n1. Insert\n2. Display\n3. Count Nodes\n4. Height\n5. Mirror Image\n0. Exit\nEnter choice: ";
        cin >> choice;
        if (choice == 1) {
            cout << "Enter value: "; cin >> val; tree.insert(val);
        } else if (choice == 2) tree.display();
        else if (choice == 3) tree.countNodes();
        else if (choice == 4) tree.computeHeight();
        else if (choice == 5) tree.mirrorImage();
        else if (choice == 0) break;
    }
    return 0;
}
```

## Sample Output
```
Enter value: 50
Enter value: 30
Enter value: 70
Display: 30 50 70
Total nodes: 3
Height of tree: 2
After Mirror: 70 50 30
```

## Pseudocode
- Insert nodes normally.
- Count recursively → 1 + left + right.
- Height = 1 + max(height(left), height(right)).
- Mirror → recursively swap left/right.
