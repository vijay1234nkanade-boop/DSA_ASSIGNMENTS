# Assignment 53: Implement Collision Resolution Using Linked Lists

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Node {
    int key;
    Node* next;
    Node(int k): key(k), next(nullptr) {}
};

class HashTable {
    Node** table;
    int size;

public:
    HashTable(int s): size(s) {
        table = new Node*[size];
        for (int i = 0; i < size; i++) table[i] = nullptr;
    }

    int hashFunc(int key) { return key % size; }

    void insert(int key) {
        int index = hashFunc(key);
        Node* newNode = new Node(key);
        newNode->next = table[index];
        table[index] = newNode;
    }

    bool search(int key) {
        int index = hashFunc(key);
        Node* temp = table[index];
        while (temp) {
            if (temp->key == key) return true;
            temp = temp->next;
        }
        return false;
    }

    void display() {
        for (int i = 0; i < size; i++) {
            cout << i << ": ";
            Node* temp = table[i];
            while (temp) {
                cout << temp->key << " -> ";
                temp = temp->next;
            }
            cout << "NULL\n";
        }
    }
};

int main() {
    int size, n, key;
    cout << "Enter table size: ";
    cin >> size;
    HashTable ht(size);

    cout << "Enter number of elements: ";
    cin >> n;
    for (int i = 0; i < n; i++) {
        cout << "Enter key: ";
        cin >> key;
        ht.insert(key);
    }

    ht.display();
    cout << "Enter key to search: ";
    cin >> key;
    cout << (ht.search(key) ? "Found" : "Not Found") << "\n";
    return 0;
}
```

## Sample Output
```
Enter table size: 5
Enter number of elements: 5
Enter key: 12
Enter key: 15
Enter key: 25
Enter key: 30
Enter key: 11
0: NULL
1: 11 -> NULL
2: 12 -> NULL
3: NULL
4: 30 -> 25 -> 15 -> NULL
Enter key to search: 15
Found
```

## Pseudocode
- Use hash function `key % size`.  
- Each index holds linked list of keys.  
- Insert → prepend new node.  
- Search → traverse linked list at index.
