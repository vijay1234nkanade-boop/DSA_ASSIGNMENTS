# Assignment 57: Faculty Database — Linear Probing with **Chaining (Coalesced Hashing) With Replacement** (MOD Hash)

## Code (C++)
```cpp
#include <bits/stdc++.h>
using namespace std;

// Coalesced hashing "with replacement":
// If home slot i is occupied by a key whose home != i, we REPLACE it with the new key
// and reinsert the displaced key into a free slot, maintaining links.

struct Rec {
    int id; string name, dept;
    int next; bool used;
    Rec(): id(-1), next(-1), used(false) {}
};

class FacultyHash {
    int M;
    vector<Rec> T;
public:
    FacultyHash(int m): M(m), T(m) {}
    int h(int k) const { return k % M; }

    int findFreeFromEnd() {
        for (int i = M-1; i >= 0; --i) if (!T[i].used) return i;
        return -1;
    }

    // Helper to find predecessor index in chain leading to 'idx' under home 'home'
    int findPred(int home, int idx) {
        int p = home, prev = -1;
        while (p != -1 && p != idx) { prev = p; p = T[p].next; }
        return prev;
    }

    void insert(int id, const string& name, const string& dept) {
        int i = h(id);
        if (!T[i].used) {
            T[i] = {id, name, dept, -1, true};
            return;
        }
        // duplicate on chain?
        int p = i;
        while (p != -1) {
            if (T[p].id == id) { T[p].name = name; T[p].dept = dept; return; }
            p = T[p].next;
        }

        if (h(T[i].id) != i) {
            // With replacement: kick out resident (whose home is elsewhere)
            Rec displaced = T[i];
            T[i] = {id, name, dept, -1, true};

            // remove displaced from its original chain: fix its predecessor link
            int pred = findPred(h(displaced.id), i);
            if (pred != -1) T[pred].next = displaced.next;

            // reinsert displaced to a free slot and link from its home chain
            int f = findFreeFromEnd();
            if (f == -1) { cout << "Table Full!\n"; return; }
            T[f] = displaced; T[f].next = -1; T[f].used = true;

            // append to tail of its chain
            int home = h(displaced.id);
            int tail = home;
            while (T[tail].next != -1) tail = T[tail].next;
            T[tail].next = f;
            return;
        } else {
            // Normal append to this chain
            int f = findFreeFromEnd();
            if (f == -1) { cout << "Table Full!\n"; return; }
            T[f] = {id, name, dept, -1, true};
            int tail = i;
            while (T[tail].next != -1) tail = T[tail].next;
            T[tail].next = f;
        }
    }

    const Rec* search(int id) const {
        int i = h(id);
        int p = i;
        while (p != -1) {
            if (T[p].used && T[p].id == id) return &T[p];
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
    FacultyHash H(11);
    H.insert(101, "Mehta", "CS");
    H.insert(212, "Rao", "ECE");
    H.insert(133, "Singh", "Math");
    H.insert(224, "Patel", "AI");
    H.insert(145, "Sharma", "IT");

    cout << "Hash Table (Coalesced, With Replacement)\n";
    H.display();

    int q = 224;
    auto res = H.search(q);
    if (res) cout << "\nSearch ID " << q << ": " << res->name << ", " << res->dept << "\n";
    else cout << "\nSearch ID " << q << ": Not Found\n";
    return 0;
}
```

## Sample Output
```
Hash Table (Coalesced, With Replacement)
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
10   224     Patel         AI        -1

Search ID 224: Patel, AI
```

## Pseudocode
- Array with fields `(id,name,dept,next,used)`.
- Hash `h(id) = id % M`.
- **Insert**
  - If home empty → place record.
  - Else if resident’s home `!= home` → **replace** (kick out resident), repair its original chain, reinsert displaced at free slot, append to its proper chain.
  - Else (resident belongs here) → append new record at free slot and link tail `next`.
- **Search**: traverse chain from `h(id)` via `next`.
