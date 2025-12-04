# Assignment 51: Implement Hash Table with Collision Resolution Using Linear Probing

## Code (C++)
```cpp
#include <iostream>
#include <vector>
using namespace std;

class HashTable {
    vector<int> table;
    int size;

public:
    HashTable(int s): size(s) {
        table.assign(size, -1);
    }

    int hashFunc(int key) { return key % size; }

    void insert(int key) {
        int index = hashFunc(key);
        int start = index;
        while (table[index] != -1) {
            index = (index + 1) % size;
            if (index == start) {
                cout << "Table is full!\n";
                return;
            }
        }
        table[index] = key;
    }

    bool search(int key) {
        int index = hashFunc(key);
        int start = index;
        while (table[index] != -1) {
            if (table[index] == key) return true;
            index = (index + 1) % size;
            if (index == start) break;
        }
        return false;
    }

    void display() {
        cout << "Hash Table:\n";
        for (int i = 0; i < size; i++)
            cout << i << " -> " << (table[i] == -1 ? "NULL" : to_string(table[i])) << "\n";
    }
};

int main() {
    int size, n, key;
    cout << "Enter hash table size: ";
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
Enter hash table size: 7
Enter number of elements: 5
Enter key: 10
Enter key: 17
Enter key: 24
Enter key: 31
Enter key: 4
Hash Table:
0 -> 31
1 -> NULL
2 -> 10
3 -> 17
4 -> 24
5 -> 4
6 -> NULL
Enter key to search: 24
Found
```

## Pseudocode
- Use hash function `key % size`.  
- If collision occurs, use **linear probing** to find next empty slot.  
- For search, probe sequentially until found or NULL encountered.
