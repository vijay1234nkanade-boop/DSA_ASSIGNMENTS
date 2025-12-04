# Assignment 54: Store and Retrieve Student Records Using Roll Numbers

## Code (C++)
```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

struct Student {
    int roll;
    string name;
    Student(int r, string n): roll(r), name(n) {}
};

class HashTable {
    int size;
    vector<vector<Student>> table;

public:
    HashTable(int s): size(s) {
        table.resize(size);
    }

    int hashFunc(int roll) { return roll % size; }

    void insert(int roll, string name) {
        int index = hashFunc(roll);
        table[index].push_back(Student(roll, name));
    }

    void search(int roll) {
        int index = hashFunc(roll);
        for (auto &s : table[index]) {
            if (s.roll == roll) {
                cout << "Found: " << s.roll << " - " << s.name << "\n";
                return;
            }
        }
        cout << "Record not found\n";
    }

    void display() {
        for (int i = 0; i < size; i++) {
            cout << i << ": ";
            for (auto &s : table[i]) {
                cout << "(" << s.roll << ", " << s.name << ") -> ";
            }
            cout << "NULL\n";
        }
    }
};

int main() {
    HashTable ht(10);
    ht.insert(101, "Ayush");
    ht.insert(111, "Pooja");
    ht.insert(121, "Raj");
    ht.insert(131, "Neha");
    ht.display();

    ht.search(111);
    ht.search(150);
    return 0;
}
```

## Sample Output
```
0: NULL
1: (111, Pooja) -> (121, Raj) -> (131, Neha) -> NULL
2: NULL
3: NULL
4: NULL
5: NULL
6: NULL
7: NULL
8: NULL
9: (101, Ayush) -> NULL
Found: 111 - Pooja
Record not found
```

## Pseudocode
- Use roll number as key → `key % size`.  
- Store student records in lists at hashed index.  
- Search by roll number, display record if found.
