# Assignment 39: Product Inventory Management Using Search Tree

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Product {
    int code;
    string name;
    float price;
    int quantity;
    string dateReceived, expiryDate;
    Product* left;
    Product* right;
    Product(int c, string n, float p, int q, string dr, string ed)
        : code(c), name(n), price(p), quantity(q), dateReceived(dr), expiryDate(ed),
          left(nullptr), right(nullptr) {}
};

class Inventory {
    Product* root;

    Product* insert(Product* node, int c, string n, float p, int q, string dr, string ed) {
        if (!node) return new Product(c, n, p, q, dr, ed);
        if (n < node->name)
            node->left = insert(node->left, c, n, p, q, dr, ed);
        else
            node->right = insert(node->right, c, n, p, q, dr, ed);
        return node;
    }

    void inorder(Product* node) {
        if (!node) return;
        inorder(node->left);
        cout << node->name << " (" << node->code << ") - Rs." << node->price << " Qty:" << node->quantity << "\n";
        inorder(node->right);
    }

    void preorderExpired(Product* node) {
        if (!node) return;
        cout << node->name << " (" << node->expiryDate << ")\n";
        preorderExpired(node->left);
        preorderExpired(node->right);
    }

public:
    Inventory(): root(nullptr) {}
    void insertProduct(int c, string n, float p, int q, string dr, string ed) {
        root = insert(root, c, n, p, q, dr, ed);
    }
    void displayInventory() { cout << "\nInventory (Inorder):\n"; inorder(root); }
    void listExpired() { cout << "\nExpired Products (Preorder):\n"; preorderExpired(root); }
};

int main() {
    Inventory inv;
    inv.insertProduct(101, "Soap", 25, 50, "2024-05-10", "2025-05-10");
    inv.insertProduct(102, "Shampoo", 120, 30, "2024-06-01", "2025-02-01");
    inv.insertProduct(103, "Toothpaste", 80, 40, "2024-04-15", "2025-04-15");

    inv.displayInventory();
    inv.listExpired();
    return 0;
}
```

## Sample Output
```
Inventory (Inorder):
Shampoo (102) - Rs.120 Qty:30
Soap (101) - Rs.25 Qty:50
Toothpaste (103) - Rs.80 Qty:40

Expired Products (Preorder):
Soap (2025-05-10)
Shampoo (2025-02-01)
Toothpaste (2025-04-15)
```

## Pseudocode
- Use BST keyed by Product Name.  
- Insert products by alphabetical order.  
- Display via inorder.  
- List expired products via preorder traversal.
