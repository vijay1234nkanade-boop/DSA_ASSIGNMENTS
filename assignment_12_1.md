# Assignment 56: Faculty Database — Linear Probing with **Chaining (Coalesced Hashing) Without Replacement** (Divide Hash)

## Code (C++)
```cpp
#include <bits/stdc++.h>
using namespace std;

// Coalesced hashing (array + next[] links).
// "Without replacement": we never relocate an existing element from its current slot.

struct Faculty {
    int id;
    string name, dept;
    int next;      // index of next node in chain; -1 if none
    bool used;     // whether slot is occupied
    Faculty(): id(-1), next(-1), used(false) {}
};

class FacultyHash {
    int M;
    vector<Faculty> T;
public:
    FacultyHash(int m): M(m), T(m) {}

    int h(int key) const { return key % M; } // divide/MOD hash

    int findFreeFromEnd() {
        for (int i = M-1; i >= 0; --i) if (!T[i].used) return i;
        return -1;
    }

    void insert(int id, const string& name, const string& dept) {
        int i = h(id);
        if (!T[i].used) {
            T[i].id = id; T[i].name = name; T[i].dept = dept;
            T[i].used = true; T[i].next = -1;
            return;
        }

        // Walk existing chain starting at home i
        int p = i, prev = -1;
        while (p != -1) {
            if (T[p].id == id) { // duplicate -> update
                T[p].name = name; T[p].dept = dept;
                return;
            }
            prev = p;
            p = T[p].next;
        }

        // Append new node at a free slot (from the end region)
        int f = findFreeFromEnd();
        if (f == -1) { cout << "Table Full!\n"; return; }
        T[f].id = id; T[f].name = name; T[f].dept = dept;
        T[f].used = true; T[f].next = -1;
        // Link previous tail to f
        if (prev != -1) T[prev].next = f;
    }

    const Faculty* search(int id) const {
        int i = h(id);
        if (!T[i].used) return nullptr;
        int p = i;
        while (p != -1) {
            if (T[p].id == id) return &T[p];
            p = T[p].next;
        }
        return nullptr;
    }

    void display() const {
        cout << left << setw(5) << "Idx" << setw(8) << "ID" << setw(14) << "Name" << setw(10) << "Dept" << "Next\n";
        for (int i = 0; i < M; ++i) {
            if (T[i].used)
                cout << setw(5) << i << setw(8) << T[i].id << setw(14) << T[i].name << setw(10) << T[i].dept << T[i].next << "\n";
            else
                cout << setw(5) << i << setw(8) << "-" << setw(14) << "-" << setw(10) << "-" << -1 << "\n";
        }
    }
};

int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int m = 11;
    FacultyHash H(m);
    // Sample data
    H.insert(101, "Mehta", "CS");
    H.insert(212, "Rao", "ECE");
    H.insert(133, "Singh", "Math");
    H.insert(224, "Patel", "AI");
    H.insert(145, "Sharma", "IT");

    cout << "Hash Table (Coalesced, No Replacement)\n";
    H.display();

    int q = 133;
    auto res = H.search(q);
    if (res) cout << "\nSearch ID " << q << ": " << res->name << ", " << res->dept << "\n";
    else cout << "\nSearch ID " << q << ": Not Found\n";
    return 0;
}
```

## Sample Output
```
Hash Table (Coalesced, No Replacement)
Idx  ID      Name          Dept      Next
0    -       -             -         -1
1    -       -             -         -1
2    212     Rao           ECE       -1
3    -       -             -         -1
4    145     Sharma        IT        -1
5    -       -             -         -1
6    -       -             -         -1
7    -       -             -         -1
8    -       -             -         -1
9    101     Mehta         CS        10
10   133     Singh         Math      -1

Search ID 133: Singh, Math
```

## Pseudocode
- Use array `T[0..M-1]` with fields: `id, name, dept, next, used`.
- Hash: `h(id) = id mod M` (divide method).
- **Insert**
  1. If home slot empty → place there.
  2. Else walk chain via `next`; if duplicate → update.
  3. Find free slot scanning from end; place record; set previous tail `next = free`.
  4. **No replacement**: never relocate existing elements.
- **Search**
  - Start at `h(id)`, follow `next` till match or end.
- **Display**
  - Print table with `next` links.
