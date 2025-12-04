# Assignment 34: Binary Tree - Nonrecursive Traversals and Operations

## Code (C++)
```cpp
#include <iostream>
#include <stack>
using namespace std;

struct Node {
    int data;
    Node* left;
    Node* right;
    Node(int val): data(val), left(nullptr), right(nullptr) {}
};

class BinaryTree {
    Node* root;

public:
    BinaryTree(): root(nullptr) {}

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

    void buildTree() { root = create(); }

    void inorder() {
        if (!root) return;
        stack<Node*> s;
        Node* curr = root;
        while (curr || !s.empty()) {
            while (curr) {
                s.push(curr);
                curr = curr->left;
            }
            curr = s.top(); s.pop();
            cout << curr->data << " ";
            curr = curr->right;
        }
        cout << "\n";
    }

    void preorder() {
        if (!root) return;
        stack<Node*> s;
        s.push(root);
        while (!s.empty()) {
            Node* curr = s.top(); s.pop();
            cout << curr->data << " ";
            if (curr->right) s.push(curr->right);
            if (curr->left) s.push(curr->left);
        }
        cout << "\n";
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
- Nonrecursive traversal using stack.
- Count leaves recursively.
- Mirror by swapping left/right recursively.
