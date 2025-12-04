# Assignment 23: Implement Multiple Stacks in a Single Array (k-Stacks) in C++

## Code (C++)
```cpp
#include <iostream>
#include <vector>
using namespace std;

// Implementation of k stacks in a single array of size n
class KStacks {
    int k, n;
    vector<int> arr, top, next;
    int freeTop;
public:
    KStacks(int kStacks, int capacity)
        : k(kStacks), n(capacity), arr(capacity), top(kStacks, -1), next(capacity), freeTop(0) {
        for (int i = 0; i < n - 1; ++i) next[i] = i + 1;
        next[n - 1] = -1;
    }

    bool isFull() const { return freeTop == -1; }
    bool isEmpty(int sn) const { return top[sn] == -1; }

    void push(int sn, int val) {
        if (isFull()) { cout << "Stack Overflow\n"; return; }
        if (sn < 0 || sn >= k) { cout << "Invalid stack number\n"; return; }
        int i = freeTop;           // get free index
        freeTop = next[i];         // update free list to next slot
        arr[i] = val;              // put data
        next[i] = top[sn];         // link old top to next of new index
        top[sn] = i;               // new top is this index
    }

    int pop(int sn) {
        if (sn < 0 || sn >= k) { cout << "Invalid stack number\n"; return INT_MIN; }
        if (isEmpty(sn)) { cout << "Stack Underflow\n"; return INT_MIN; }
        int i = top[sn];           // index of top item in stack sn
        top[sn] = next[i];         // set new top to previous element
        int val = arr[i];          // popped value
        next[i] = freeTop;         // add this slot to free list
        freeTop = i;               // new head of free list
        return val;
    }

    void display(int sn) const {
        if (sn < 0 || sn >= k) { cout << "Invalid stack number\n"; return; }
        if (isEmpty(sn)) { cout << "Stack " << sn << " is empty\n"; return; }
        cout << "Stack " << sn << " (top -> bottom): ";
        for (int i = top[sn]; i != -1; i = next[i]) {
            cout << arr[i];
            if (next[i] != -1) cout << " -> ";
        }
        cout << "\n";
    }
};

int main(){
    int k, n;
    cout << "Enter number of stacks (k) and capacity (n): ";
    cin >> k >> n;
    KStacks ks(k, n);

    int choice;
    while (true) {
        cout << "\nA) Push  B) Pop  C) Display  D) Overflow?  E) Underflow?  0) Exit\n";
        cout << "Enter choice: ";
        char ch; cin >> ch;
        if (ch == '0') break;
        if (ch=='A' || ch=='a') {
            int sn, val; cout << "Stack no (0.." << k-1 << "): "; cin >> sn; cout << "Value: "; cin >> val;
            if (ks.isFull()) cout << "Stack Overflow\n";
            else ks.push(sn, val);
        } else if (ch=='B' || ch=='b') {
            int sn; cout << "Stack no: "; cin >> sn;
            int v = ks.pop(sn);
            if (v!=INT_MIN) cout << "Popped: " << v << "\n";
        } else if (ch=='C' || ch=='c') {
            int sn; cout << "Stack no: "; cin >> sn; ks.display(sn);
        } else if (ch=='D' || ch=='d') {
            cout << (ks.isFull() ? "Overflow: true" : "Overflow: false") << "\n";
        } else if (ch=='E' || ch=='e') {
            int sn; cout << "Stack no: "; cin >> sn;
            cout << (ks.isEmpty(sn) ? "Underflow: true" : "Underflow: false") << "\n";
        } else {
            cout << "Invalid choice\n";
        }
    }
    return 0;
}
```

## Sample Output
```
Enter number of stacks (k) and capacity (n): 3 10
A) Push  B) Pop  C) Display  D) Overflow?  E) Underflow?  0) Exit
Enter choice: A
Stack no (0..2): 0
Value: 11
Enter choice: A
Stack no (0..2): 1
Value: 22
Enter choice: A
Stack no (0..2): 0
Value: 33
Enter choice: C
Stack no: 0
Stack 0 (top -> bottom): 33 -> 11
Enter choice: B
Stack no: 0
Popped: 33
Enter choice: E
Stack no: 2
Underflow: true
Enter choice: 0
```

## Pseudocode
- Maintain arrays: `arr[n]` (data), `top[k]` (top indices), `next[n]` (links/free list), and `freeTop`.
- Initialize free list: `next[i]=i+1`, `next[n-1]=-1`, `freeTop=0`, `top[*]=-1`.
- `push(sn,val)`:
  - If `freeTop==-1` → Overflow.
  - Take free index `i = freeTop`; `freeTop = next[i]`; set `arr[i]=val`; `next[i]=top[sn]`; `top[sn]=i`.
- `pop(sn)`:
  - If `top[sn]==-1` → Underflow.
  - `i=top[sn]`; `top[sn]=next[i]`; return `arr[i]`; put `i` back to free list: `next[i]=freeTop`; `freeTop=i`.
- `display(sn)`: traverse indexes via `next` starting at `top[sn]`.
