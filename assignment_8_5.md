# Assignment 40: Product Deletion in Inventory Tree

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Product {
    int code;
    string name, expiry;
    Product* left;
    Product* right;
    Product(int c, string n, string e): code(c), name(n), expiry(e), left(nullptr), right(nullptr) {}
};

class Inventory {
    Product* root;

    Product* insert(Product* node, int c, string n, string e) {
        if (!node) return new Product(c, n, e);
        if (c < node->code) node->left = insert(node->left, c, n, e);
        else node->right = insert(node->right, c, n, e);
        return node;
    }

    Product* findMin(Product* node) {
        while (node && node->left) node = node->left;
        return node;
    }

    Product* deleteByCode(Product* node, int c) {
        if (!node) return node;
        if (c < node->code) node->left = deleteByCode(node->left, c);
        else if (c > node->code) node->right = deleteByCode(node->right, c);
        else {
            if (!node->left) return node->right;
            if (!node->right) return node->left;
            Product* temp = findMin(node->right);
            node->code = temp->code;
            node->name = temp->name;
            node->expiry = temp->expiry;
            node->right = deleteByCode(node->right, temp->code);
        }
        return node;
    }

    void inorder(Product* node) {
        if (!node) return;
        inorder(node->left);
        cout << node->code << " - " << node->name << " (" << node->expiry << ")\n";
        inorder(node->right);
    }

public:
    Inventory(): root(nullptr) {}
    void insertProduct(int c, string n, string e) { root = insert(root, c, n, e); }
    void deleteProduct(int c) { root = deleteByCode(root, c); }
    void display() { cout << "\nInventory:\n"; inorder(root); }
};

int main() {
    Inventory inv;
    inv.insertProduct(101, "Soap", "2025-05-10");
    inv.insertProduct(102, "Shampoo", "2025-02-01");
    inv.insertProduct(103, "Toothpaste", "2025-04-15");

    cout << "Before Deletion:";
    inv.display();
    inv.deleteProduct(102);
    cout << "\nAfter Deletion:";
    inv.display();
    return 0;
}
```

## Sample Output
```
Before Deletion:
101 - Soap (2025-05-10)
102 - Shampoo (2025-02-01)
103 - Toothpaste (2025-04-15)

After Deletion:
101 - Soap (2025-05-10)
103 - Toothpaste (2025-04-15)
```

## Pseudocode
- Use BST keyed by product code.  
- Implement `deleteByCode()` recursively.  
- Handle all cases: no child, one child, two children.  
- Display inventory inorder after deletion.
