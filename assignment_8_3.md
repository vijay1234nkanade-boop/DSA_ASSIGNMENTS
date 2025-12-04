# Assignment 38: Employee Search and Sort Using Tree

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Employee {
    int id;
    string name;
    Employee* left;
    Employee* right;
    Employee(int i, string n): id(i), name(n), left(nullptr), right(nullptr) {}
};

class EmployeeTree {
    Employee* root;

    Employee* insert(Employee* node, int id, string name) {
        if (!node) return new Employee(id, name);
        if (id < node->id) node->left = insert(node->left, id, name);
        else if (id > node->id) node->right = insert(node->right, id, name);
        return node;
    }

    void inorder(Employee* node) {
        if (!node) return;
        inorder(node->left);
        cout << node->id << " - " << node->name << "\n";
        inorder(node->right);
    }

    Employee* search(Employee* node, int id) {
        if (!node || node->id == id) return node;
        if (id < node->id) return search(node->left, id);
        return search(node->right, id);
    }

public:
    EmployeeTree(): root(nullptr) {}
    void insert(int id, string name) { root = insert(root, id, name); }
    void displaySorted() { cout << "\nEmployees Sorted by ID:\n"; inorder(root); }
    void searchEmployee(int id) {
        Employee* e = search(root, id);
        if (e) cout << "Employee Found: " << e->id << " - " << e->name << "\n";
        else cout << "Employee Not Found\n";
    }
};

int main() {
    EmployeeTree et;
    int choice, id;
    string name;
    while (true) {
        cout << "\n1. Insert Employee\n2. Display Sorted\n3. Search Employee\n0. Exit\nEnter choice: ";
        cin >> choice;
        if (choice == 1) {
            cout << "Enter ID and Name: ";
            cin >> id >> name;
            et.insert(id, name);
        } else if (choice == 2) et.displaySorted();
        else if (choice == 3) {
            cout << "Enter ID to search: ";
            cin >> id;
            et.searchEmployee(id);
        } else if (choice == 0) break;
    }
    return 0;
}
```

## Sample Output
```
1. Insert Employee
2. Display Sorted
3. Search Employee
0. Exit
Enter choice: 1
Enter ID and Name: 101 Ayush
Enter choice: 1
Enter ID and Name: 105 Neha
Enter choice: 2
Employees Sorted by ID:
101 - Ayush
105 - Neha
Enter choice: 3
Enter ID to search: 105
Employee Found: 105 - Neha
```

## Pseudocode
- BST keyed by Employee ID.  
- Insertion → based on ID.  
- Inorder traversal → displays sorted employees.  
- Search → find by ID.
