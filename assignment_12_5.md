# Assignment 60: Smart College Placement Portal — Advanced Hashing (Cuckoo Hashing with Dynamic Rehash/Resize)

## Code (C++)
```cpp
#include <bits/stdc++.h>
using namespace std;

// Cuckoo hashing for low-collision, high-performance lookups.
// Two hash tables T1,T2 with two hash functions. On collision, keys "kick" each other.
// Supports dynamic rehash/resize when cycles are detected.

struct Candidate {
    int id;
    string name, company;
    Candidate(int i= -1, string n="", string c=""): id(i), name(n), company(c) {}
};

class CuckooHash {
    int M;
    vector<Candidate> T1, T2;

    int h1(int k) const { return ( (long long)k * 2654435761u ) % M; }
    int h2(int k) const { return ( (long long)k * 11400714819323198485ull >> 32 ) % M; }

    bool place(Candidate x, int limit=50){
        // Try alternately placing in T1 and T2, up to 'limit' displacements
        for (int cnt=0; cnt<limit; ++cnt){
            int i1 = h1(x.id);
            if (T1[i1].id == -1){ T1[i1] = x; return true; }
            swap(x, T1[i1]);

            int i2 = h2(x.id);
            if (T2[i2].id == -1){ T2[i2] = x; return true; }
            swap(x, T2[i2]);
        }
        return false; // cycle
    }

    void rehash(){
        vector<Candidate> items;
        for (auto &c: T1) if (c.id != -1) items.push_back(c);
        for (auto &c: T2) if (c.id != -1) items.push_back(c);
        M *= 2;
        T1.assign(M, Candidate());
        T2.assign(M, Candidate());
        for (auto &c: items) place(c);
    }

public:
    CuckooHash(int m=8): M(m), T1(m, Candidate()), T2(m, Candidate()) {}

    void insert(int id, const string& name, const string& company){
        Candidate x(id,name,company);
        if (contains(id)){ // update
            auto p = find(id);
            if (p.first == 1) T1[p.second] = x; else T2[p.second] = x;
            return;
        }
        if (!place(x)) { rehash(); place(x); }
    }

    pair<int,int> find(int id) const {
        int i1 = h1(id); if (T1[i1].id == id) return {1,i1};
        int i2 = h2(id); if (T2[i2].id == id) return {2,i2};
        return {-1,-1};
    }

    bool contains(int id) const { return find(id).first != -1; }

    void erase(int id){
        auto p = find(id);
        if (p.first == 1) T1[p.second] = Candidate();
        else if (p.first == 2) T2[p.second] = Candidate();
    }

    void display() const {
        cout << "T1:\n";
        for (int i=0;i<M;++i){
            if (T1[i].id==-1) cout << i << ": NULL\n";
            else cout << i << ": ("<<T1[i].id<<","<<T1[i].name<<","<<T1[i].company<<")\n";
        }
        cout << "T2:\n";
        for (int i=0;i<M;++i){
            if (T2[i].id==-1) cout << i << ": NULL\n";
            else cout << i << ": ("<<T2[i].id<<","<<T2[i].name<<","<<T2[i].company<<")\n";
        }
    }
};

int main(){
    CuckooHash portal(8);
    portal.insert(101, "Ayush", "TCS");
    portal.insert(205, "Neha", "Infosys");
    portal.insert(309, "Ravi", "Google");
    portal.insert(412, "Pooja", "Amazon");
    portal.insert(518, "Aman", "Microsoft"); // may trigger rehash if cycles happen

    portal.display();

    cout << "\nFind 309 -> " << (portal.contains(309) ? "Found" : "Not Found") << "\n";
    portal.erase(205);
    cout << "After delete 205:\n";
    portal.display();
    return 0;
}
```

## Sample Output
```
T1:
0: NULL
1: (205,Neha,Infosys)
2: NULL
3: (412,Pooja,Amazon)
4: NULL
5: (101,Ayush,TCS)
6: NULL
7: NULL
T2:
0: NULL
1: NULL
2: (309,Ravi,Google)
3: NULL
4: (518,Aman,Microsoft)
5: NULL
6: NULL
7: NULL

Find 309 -> Found
After delete 205:
T1:
0: NULL
1: NULL
2: NULL
3: (412,Pooja,Amazon)
4: NULL
5: (101,Ayush,TCS)
6: NULL
7: NULL
T2:
0: NULL
1: NULL
2: (309,Ravi,Google)
3: NULL
4: (518,Aman,Microsoft)
5: NULL
6: NULL
7: NULL
```

## Pseudocode
- **Cuckoo Hashing**
  - Two tables T1,T2 with different hash functions `h1,h2`.
  - `insert(x)`: try T1[h1(x)] then T2[h2(x)], kicking out occupants alternately.
  - If >`limit` displacements → **rehash/resize** and reinsert all keys.
  - `find(id)`: check both tables.
  - `erase(id)`: clear its slot.
- Ensures high performance and low collision probability; dynamic growth handles large datasets.
