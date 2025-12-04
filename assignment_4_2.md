# Assignment 17: Polynomial Addition Using Singly Linked List in C++

## Code (C++)
```cpp
#include <iostream>
using namespace std;

struct Node {
    int coeff, pow;
    Node* next;
};

class Polynomial {
    Node* head;
public:
    Polynomial() { head = nullptr; }

    void insert(int c, int p) {
        Node* newNode = new Node{c, p, nullptr};
        if (!head)
            head = newNode;
        else {
            Node* temp = head;
            while (temp->next) temp = temp->next;
            temp->next = newNode;
        }
    }

    void display() {
        Node* temp = head;
        while (temp) {
            cout << temp->coeff << "x^" << temp->pow;
            if (temp->next) cout << " + ";
            temp = temp->next;
        }
        cout << endl;
    }

    static Polynomial add(Polynomial p1, Polynomial p2) {
        Polynomial result;
        Node *a = p1.head, *b = p2.head;
        while (a && b) {
            if (a->pow == b->pow) {
                result.insert(a->coeff + b->coeff, a->pow);
                a = a->next; b = b->next;
            } else if (a->pow > b->pow) {
                result.insert(a->coeff, a->pow);
                a = a->next;
            } else {
                result.insert(b->coeff, b->pow);
                b = b->next;
            }
        }
        while (a) { result.insert(a->coeff, a->pow); a = a->next; }
        while (b) { result.insert(b->coeff, b->pow); b = b->next; }
        return result;
    }
};

int main() {
    Polynomial p1, p2;
    int n, c, p;

    cout << "Enter number of terms for Polynomial 1: ";
    cin >> n;
    for (int i = 0; i < n; i++) {
        cout << "Enter coeff and power: ";
        cin >> c >> p;
        p1.insert(c, p);
    }

    cout << "Enter number of terms for Polynomial 2: ";
    cin >> n;
    for (int i = 0; i < n; i++) {
        cout << "Enter coeff and power: ";
        cin >> c >> p;
        p2.insert(c, p);
    }

    cout << "Polynomial 1: "; p1.display();
    cout << "Polynomial 2: "; p2.display();

    Polynomial sum = Polynomial::add(p1, p2);
    cout << "Sum: "; sum.display();
    return 0;
}
```

## Sample Output
```
Enter number of terms for Polynomial 1: 3
Enter coeff and power: 3 2
Enter coeff and power: 2 1
Enter coeff and power: 1 0
Enter number of terms for Polynomial 2: 2
Enter coeff and power: 1 1
Enter coeff and power: 4 0

Polynomial 1: 3x^2 + 2x^1 + 1x^0
Polynomial 2: 1x^1 + 4x^0
Sum: 3x^2 + 3x^1 + 5x^0
```

## Pseudocode
- Define Node with `coeff`, `pow`, `next`.  
- Insert terms in decreasing power order.  
- Traverse both lists:  
  - If powers match → add coefficients.  
  - Else → append larger power term.  
- Display sum polynomial.
