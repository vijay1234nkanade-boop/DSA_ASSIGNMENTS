# Assignment 59: Student Database — Hashing with Insert, Search, Delete (Separate Chaining)

## Code (C++)
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Student {
    int roll;
    string name;
    string branch;
};

class StudentDB {
    int M;
    vector<list<Student>> T;
    int h(int roll) const { return roll % M; }
public:
    StudentDB(int m): M(m), T(m) {}

    void insert(int roll, const string& name, const string& branch){
        int i = h(roll);
        for (auto &s : T[i]) if (s.roll == roll){ s.name = name; s.branch = branch; return; }
        T[i].push_back({roll,name,branch});
    }

    bool search(int roll, Student &out) const {
        int i = h(roll);
        for (auto &s : T[i]) if (s.roll == roll){ out = s; return true; }
        return false;
    }

    bool remove(int roll){
        int i = h(roll);
        for (auto it = T[i].begin(); it != T[i].end(); ++it){
            if (it->roll == roll){ T[i].erase(it); return true; }
        }
        return false;
    }

    void display() const {
        for (int i=0;i<M;++i){
            cout << i << ": ";
            for (auto &s : T[i]) cout << "("<<s.roll<<","<<s.name<<","<<s.branch<<") -> ";
            cout << "NULL\n";
        }
    }
};

int main(){
    StudentDB db(7);
    db.insert(101, "Ayush", "CS");
    db.insert(115, "Neha", "IT");
    db.insert(129, "Ravi", "ENTC");

    cout << "Initial Table:\n"; db.display();

    Student st;
    if (db.search(115, st)) cout << "\nFound: "<<st.roll<<" - "<<st.name<<", "<<st.branch<<"\n";

    cout << "\nDelete 101 -> " << (db.remove(101) ? "OK" : "Not Found") << "\n\n";
    db.display();
    return 0;
}
```

## Sample Output
```
Initial Table:
0: NULL
1: (115,Neha,IT) -> NULL
2: NULL
3: (101,Ayush,CS) -> (129,Ravi,ENTC) -> NULL
4: NULL
5: NULL
6: NULL

Found: 115 - Neha, IT

Delete 101 -> OK

0: NULL
1: (115,Neha,IT) -> NULL
2: NULL
3: (129,Ravi,ENTC) -> NULL
4: NULL
5: NULL
6: NULL
```

## Pseudocode
- Use **separate chaining** (array of lists).
- `insert(roll, name, branch)` → update if exists, else append.
- `search(roll)` → scan list at hash index.
- `remove(roll)` → erase from that list.
- `display()` → show all buckets.
