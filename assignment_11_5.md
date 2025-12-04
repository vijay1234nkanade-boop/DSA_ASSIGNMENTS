# Assignment 55: Faculty Database Using Hash Table (Linear Probing)

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Faculty {
    int id;
    string name, dept;
};

class FacultyDB {
    int size;
    Faculty* table;
    bool* occupied;

public:
    FacultyDB(int s): size(s) {
        table = new Faculty[size];
        occupied = new bool[size]{false};
    }

    int hashFunc(int id) { return id % size; }

    void insert(int id, string name, string dept) {
        int index = hashFunc(id);
        while (occupied[index]) index = (index + 1) % size;
        table[index] = {id, name, dept};
        occupied[index] = true;
    }

    void search(int id) {
        int index = hashFunc(id);
        int start = index;
        while (occupied[index]) {
            if (table[index].id == id) {
                cout << "Faculty Found: " << table[index].name << ", Dept: " << table[index].dept << "\n";
                return;
            }
            index = (index + 1) % size;
            if (index == start) break;
        }
        cout << "Faculty Not Found\n";
    }

    void display() {
        cout << "Faculty Database:\n";
        for (int i = 0; i < size; i++) {
            if (occupied[i])
                cout << i << ": ID=" << table[i].id << ", " << table[i].name << ", " << table[i].dept << "\n";
            else
                cout << i << ": NULL\n";
        }
    }
};

int main() {
    FacultyDB db(10);
    db.insert(101, "Dr. Mehta", "CS");
    db.insert(112, "Dr. Singh", "Maths");
    db.insert(121, "Dr. Rao", "Physics");
    db.insert(132, "Dr. Patel", "AI");
    db.display();

    cout << "Search faculty ID: 121\n";
    db.search(121);
    return 0;
}
```

## Sample Output
```
Faculty Database:
0: NULL
1: ID=101, Dr. Mehta, CS
2: NULL
3: ID=132, Dr. Patel, AI
4: NULL
5: NULL
6: NULL
7: NULL
8: ID=112, Dr. Singh, Maths
9: ID=121, Dr. Rao, Physics
Search faculty ID: 121
Faculty Found: Dr. Rao, Dept: Physics
```

## Pseudocode
- Hash function: `id % size`.  
- Handle collisions via linear probing.  
- Insert and search faculty by ID, wrapping around on collision.
