# Assignment 36: Assign Roll Numbers Using Tree (Based on Previous Year Result)

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Node {
    string name;
    float marks;
    Node* left;
    Node* right;
    Node(string n, float m): name(n), marks(m), left(nullptr), right(nullptr) {}
};

class StudentTree {
    Node* root;

    Node* insert(Node* node, string name, float marks) {
        if (!node) return new Node(name, marks);
        if (marks > node->marks) node->left = insert(node->left, name, marks);
        else node->right = insert(node->right, name, marks);
        return node;
    }

    void assignRolls(Node* node, int &roll) {
        if (!node) return;
        assignRolls(node->left, roll);
        cout << "Roll No. " << roll++ << " - " << node->name << " (" << node->marks << ")\n";
        assignRolls(node->right, roll);
    }

public:
    StudentTree(): root(nullptr) {}
    void insert(string name, float marks) { root = insert(root, name, marks); }
    void assignRollNumbers() {
        int roll = 1;
        cout << "\nAssigned Roll Numbers (Topper gets Roll No. 1):\n";
        assignRolls(root, roll);
    }
};

int main() {
    StudentTree st;
    int n;
    string name;
    float marks;
    cout << "Enter number of students: ";
    cin >> n;
    for (int i = 0; i < n; i++) {
        cout << "Enter name and marks: ";
        cin >> name >> marks;
        st.insert(name, marks);
    }
    st.assignRollNumbers();
    return 0;
}
```

## Sample Output
```
Enter number of students: 4
Enter name and marks: Ayush 95
Enter name and marks: Neha 90
Enter name and marks: Raj 88
Enter name and marks: Pooja 97

Assigned Roll Numbers (Topper gets Roll No. 1):
Roll No. 1 - Pooja (97)
Roll No. 2 - Ayush (95)
Roll No. 3 - Neha (90)
Roll No. 4 - Raj (88)
```

## Pseudocode
- Build BST using marks (higher marks on left).  
- Perform in-order traversal, assigning roll numbers sequentially.  
- Topper (highest marks) gets roll no. 1.
