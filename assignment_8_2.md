# Assignment 37: BST Menu Operations (Insert, Delete, Find, Show)

## Code (C++)
```cpp
#include <iostream>
using namespace std;

struct Node {
    int key;
    Node* left;
    Node* right;
    Node(int k): key(k), left(nullptr), right(nullptr) {}
};

class BST {
    Node* root;

    Node* insert(Node* node, int key) {
        if (!node) return new Node(key);
        if (key < node->key) node->left = insert(node->left, key);
        else if (key > node->key) node->right = insert(node->right, key);
        return node;
    }

    Node* find(Node* node, int key) {
        if (!node || node->key == key) return node;
        if (key < node->key) return find(node->left, key);
        return find(node->right, key);
    }

    Node* findMin(Node* node) {
        while (node && node->left) node = node->left;
        return node;
    }

    Node* remove(Node* node, int key) {
        if (!node) return node;
        if (key < node->key) node->left = remove(node->left, key);
        else if (key > node->key) node->right = remove(node->right, key);
        else {
            if (!node->left) return node->right;
            if (!node->right) return node->left;
            Node* temp = findMin(node->right);
            node->key = temp->key;
            node->right = remove(node->right, temp->key);
        }
        return node;
    }

    void inorder(Node* node) {
        if (!node) return;
        inorder(node->left);
        cout << node->key << " ";
        inorder(node->right);
    }

public:
    BST(): root(nullptr) {}
    void insert(int key) { root = insert(root, key); }
    void deleteKey(int key) { root = remove(root, key); }
    void findKey(int key) {
        cout << (find(root, key) ? "Found\n" : "Not Found\n");
    }
    void show() { inorder(root); cout << "\n"; }
};

int main() {
    BST bst;
    int choice, val;
    while (true) {
        cout << "\n1.Insert\n2.Delete\n3.Find\n4.Show\n0.Exit\nEnter choice: ";
        cin >> choice;
        if (choice == 1) { cout << "Enter value: "; cin >> val; bst.insert(val); }
        else if (choice == 2) { cout << "Enter value: "; cin >> val; bst.deleteKey(val); }
        else if (choice == 3) { cout << "Enter value: "; cin >> val; bst.findKey(val); }
        else if (choice == 4) bst.show();
        else if (choice == 0) break;
    }
    return 0;
}
```

## Sample Output
```
1.Insert
2.Delete
3.Find
4.Show
0.Exit
Enter choice: 1
Enter value: 50
Enter choice: 1
Enter value: 30
Enter choice: 1
Enter value: 70
Enter choice: 4
30 50 70
Enter choice: 3
Enter value: 30
Found
Enter choice: 2
Enter value: 30
Enter choice: 4
50 70
```

## Pseudocode
- Build BST using numeric keys.  
- Insert, delete, and find using standard BST rules.  
- In-order traversal displays sorted order.
