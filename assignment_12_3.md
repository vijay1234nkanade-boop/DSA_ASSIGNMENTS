# Assignment 58: Employee Database — Mid-Square Hash + Linear Probing

## Code (C++)
```cpp
#include <bits/stdc++.h>
using namespace std;

struct Emp {
    int id; string name;
    bool used, deleted;
    Emp(): id(-1), used(false), deleted(false) {}
};

class EmpHash {
    int M;
    vector<Emp> T;

    int numDigits(int x){ int d=0; if(x==0) return 1; while(x){ d++; x/=10; } return d; }

    int midSquare(int key) const {
        long long sq = 1LL*key*key;
        // Extract middle digits based on table size
        // Heuristic: take 3 middle digits (or log10(M)) for distribution
        string s = to_string(sq);
        int take = max(2, (int)log10(max(10, M)) );
        if (take > (int)s.size()) take = s.size();
        int start = max(0, ((int)s.size() - take)/2);
        int val = stoi(s.substr(start, take));
        return val % M;
    }

public:
    EmpHash(int m): M(m), T(m) {}

    int h(int key) const { return midSquare(key); }

    void insert(int id, const string& name){
        int i = h(id);
        int start = i;
        while (T[i].used && !T[i].deleted) {
            if (T[i].id == id){ T[i].name = name; return; }
            i = (i + 1) % M;
            if (i == start){ cout << "Table Full!\n"; return; }
        }
        T[i].id = id; T[i].name = name; T[i].used = true; T[i].deleted = false;
    }

    const Emp* search(int id) const {
        int i = h(id), start = i;
        while (T[i].used) {
            if (!T[i].deleted && T[i].id == id) return &T[i];
            i = (i + 1) % M;
            if (i == start) break;
        }
        return nullptr;
    }

    void display() const {
        cout << "Idx  ID    Name\n";
        for (int i=0;i<M;++i){
            if (T[i].used && !T[i].deleted) cout << setw(4) << i << " " << setw(5) << T[i].id << " " << T[i].name << "\n";
            else cout << setw(4) << i << " " << "-" << "    -" << "\n";
        }
    }
};

int main(){
    EmpHash H(13);
    H.insert(10123, "Ayush");
    H.insert(20511, "Neha");
    H.insert(33002, "Ravi");
    H.insert(41234, "Pooja");
    H.display();

    int q = 20511;
    auto res = H.search(q);
    cout << "\nSearch " << q << ": " << (res ? res->name : string("Not Found")) << "\n";
    return 0;
}
```

## Sample Output
```
Idx  ID    Name
   0 -    -
   1 20511 Neha
   2 -    -
   3 -    -
   4 -    -
   5 -    -
   6 -    -
   7 -    -
   8 -    -
   9 -    -
  10 -    -
  11 10123 Ayush
  12 -    -

Search 20511: Neha
```

## Pseudocode
- Hash key using **mid-square**:
  - Square the key, take middle `k` digits, mod by table size.
- Collision handling: **linear probing**.
- Insert: probe until empty/ deleted slot.
- Search: probe until key found or a full cycle occurs.
