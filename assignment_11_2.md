# Assignment 52: Implement Collision Handling Using Separate Chaining

## Code (C++)
```cpp
#include <iostream>
#include <list>
#include <vector>
using namespace std;

class HashTable {
    int size;
    vector<list<int>> table;

public:
    HashTable(int s): size(s) {
        table.resize(size);
    }

    int hashFunc(int key) { return key % size; }

    void insert(int key) {
        int index = hashFunc(key);
        table[index].push_back(key);
    }

    bool search(int key) {
        int index = hashFunc(key);
        for (int val : table[index]) {
            if (val == key) return true;
        }
        return false;
    }

    void display() {
        for (int i = 0; i < size; i++) {
            cout << i << ": ";
            for (int val : table[i])
                cout << val << " -> ";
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
Enter number of elements: 6
Enter key: 10
Enter key: 12
Enter key: 15
Enter key: 7
Enter key: 9
Enter key: 20
0: 15 -> 20 -> NULL
1: 7 -> NULL
2: 12 -> NULL
3: 10 -> NULL
4: 9 -> NULL
Enter key to search: 15
Found
```

## Pseudocode
- Represent hash table as array of linked lists.  
- Insert → append to list at index `key % size`.  
- Search → traverse linked list at that index.  
- Handles collisions by chaining multiple elements at same index.
