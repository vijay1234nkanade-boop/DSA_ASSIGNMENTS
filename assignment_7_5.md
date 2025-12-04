# Assignment 35: Binary Tree - Recursive Traversals and Operations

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

class BinaryTree {
    Node* root;

    Node* create() {
        int val;
        cout << "Enter value (-1 for NULL): ";
        cin >> val;
        if (val == -1) return nullptr;
        Node* node = new Node(val);
        cout << "Enter left of " << val << "\n";
        node->left = create();
        cout << "Enter right of " << val << "\n";
        node->right = create();
        return node;
    }

    void inorder(Node* node) {
        if (!node) return;
        inorder(node->left);
        cout << node->data << " ";
        inorder(node->right);
    }

    void preorder(Node* node) {
        if (!node) return;
        cout << node->data << " ";
        preorder(node->left);
        preorder(node->right);
    }

    int countLeaf(Node* node) {
        if (!node) return 0;
        if (!node->left && !node->right) return 1;
        return countLeaf(node->left) + countLeaf(node->right);
    }

    void mirror(Node* node) {
        if (!node) return;
        mirror(node->left);
        mirror(node->right);
        swap(node->left, node->right);
    }

public:
    BinaryTree(): root(nullptr) {}
    void buildTree() { root = create(); }
    void inorder() { inorder(root); cout << "\n"; }
    void preorder() { preorder(root); cout << "\n"; }
    void displayLeaf() { cout << "Leaf nodes: " << countLeaf(root) << "\n"; }
    void mirrorTree() { mirror(root); }
};

int main() {
    BinaryTree bt;
    bt.buildTree();
    cout << "Inorder: "; bt.inorder();
    cout << "Preorder: "; bt.preorder();
    bt.displayLeaf();
    bt.mirrorTree();
    cout << "After Mirroring, Inorder: "; bt.inorder();
    return 0;
}
```

## Sample Output
```
Enter value (-1 for NULL): 10
Enter left of 10
Enter value (-1 for NULL): 5
Enter left of 5
Enter value (-1 for NULL): -1
Enter right of 5
Enter value (-1 for NULL): -1
Enter right of 10
Enter value (-1 for NULL): 20
Enter left of 20
Enter value (-1 for NULL): -1
Enter right of 20
Enter value (-1 for NULL): -1
Inorder: 5 10 20
Preorder: 10 5 20
Leaf nodes: 2
After Mirroring, Inorder: 20 10 5
```

## Pseudocode
- Recursive traversal functions.
- Recursive count of leaf nodes.
- Recursive mirror operation.
