# Assignment 11: Vertex Club Membership Management Using Singly Linked List in C++

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Member {
    int prn;
    string name;
    Member* next;
};

class VertexClub {
    Member* head;

public:
    VertexClub() {
        head = nullptr;
    }

    void addPresident(int prn, string name) {
        Member* temp = new Member{prn, name, head};
        head = temp;
    }

    void addSecretary(int prn, string name) {
        Member* temp = new Member{prn, name, nullptr};
        if (!head) {
            head = temp;
            return;
        }
        Member* curr = head;
        while (curr->next) curr = curr->next;
        curr->next = temp;
    }

    void addMember(int prn, string name, int pos) {
        if (pos == 1) {
            addPresident(prn, name);
            return;
        }
        Member* temp = new Member{prn, name, nullptr};
        Member* curr = head;
        for (int i = 1; i < pos - 1 && curr; i++) curr = curr->next;
        if (!curr) return;
        temp->next = curr->next;
        curr->next = temp;
    }

    void deletePresident() {
        if (!head) return;
        Member* temp = head;
        head = head->next;
        delete temp;
    }

    void deleteSecretary() {
        if (!head || !head->next) {
            deletePresident();
            return;
        }
        Member* curr = head;
        while (curr->next->next) curr = curr->next;
        delete curr->next;
        curr->next = nullptr;
    }

    void deleteMember(int prn) {
        if (!head) return;
        if (head->prn == prn) {
            deletePresident();
            return;
        }
        Member* curr = head;
        while (curr->next && curr->next->prn != prn) curr = curr->next;
        if (!curr->next) return;
        Member* temp = curr->next;
        curr->next = temp->next;
        delete temp;
    }

    void display() {
        Member* curr = head;
        while (curr) {
            cout << curr->prn << " " << curr->name << endl;
            curr = curr->next;
        }
    }

    int count() {
        int cnt = 0;
        Member* curr = head;
        while (curr) {
            cnt++;
            curr = curr->next;
        }
        return cnt;
    }

    void search(int prn) {
        Member* curr = head;
        while (curr) {
            if (curr->prn == prn) {
                cout << "Found: " << curr->name << endl;
                return;
            }
            curr = curr->next;
        }
        cout << "PRN not found" << endl;
    }

    void reverse() {
        Member* prev = nullptr;
        Member* curr = head;
        while (curr) {
            Member* next = curr->next;
            curr->next = prev;
            prev = curr;
            curr = next;
        }
        head = prev;
    }

    void sortByPRN() {
        for (Member* i = head; i && i->next; i = i->next) {
            for (Member* j = i->next; j; j = j->next) {
                if (i->prn > j->prn) {
                    swap(i->prn, j->prn);
                    swap(i->name, j->name);
                }
            }
        }
    }

    void concatenate(VertexClub& other) {
        if (!head) {
            head = other.head;
            return;
        }
        Member* curr = head;
        while (curr->next) curr = curr->next;
        curr->next = other.head;
    }
};

int main() {
    VertexClub divA, divB;
    divA.addPresident(101, "Alice");
    divA.addMember(102, "Bob", 2);
    divA.addSecretary(103, "Charlie");

    divB.addPresident(201, "David");
    divB.addSecretary(202, "Eva");

    cout << "Division A Members:\n";
    divA.display();

    cout << "\nDivision B Members:\n";
    divB.display();

    divA.concatenate(divB);
    cout << "\nConcatenated List:\n";
    divA.display();

    cout << "\nSorted List:\n";
    divA.sortByPRN();
    divA.display();

    cout << "\nReversed List:\n";
    divA.reverse();
    divA.display();

    cout << "\nSearch PRN 102:\n";
    divA.search(102);

    cout << "\nTotal Members: " << divA.count() << endl;

    return 0;
}

```

## Sample Output
```
Division A Members:
101 Alice
102 Bob
103 Charlie

Division B Members:
201 David
202 Eva

Concatenated List:
101 Alice
102 Bob
103 Charlie
201 David
202 Eva

Sorted List:
101 Alice
102 Bob
103 Charlie
201 David
202 Eva

Reversed List:
202 Eva
201 David
103 Charlie
102 Bob
101 Alice

Search PRN 102:
Found: Bob

Total Members: 5

```

## Pseudocode
Define a Member struct with PRN, name, and next pointer.

Create a VertexClub class with a head pointer.

Implement functions to:

Add President, Secretary, or Member at a given position

Delete President, Secretary, or Member by PRN

Display all members

Count total members

Search for a member by PRN

Reverse the list

Sort members by PRN

Concatenate two division lists

In main(), create two division lists and perform all operations.

Display results after each operation.