# Assignment 15: Binary Number Operations Using Doubly Linked List in C++

## Code (C++)
```cpp
#include <iostream>
using namespace std;

struct Node {
    int bit;
    Node* prev;
    Node* next;
    Node(int b) {
        bit = b;
        prev = next = nullptr;
    }
};

class BinaryNumber {
    Node* head;
    Node* tail;

public:
    BinaryNumber() {
        head = tail = nullptr;
    }

    void insertBit(int b) {
        Node* newNode = new Node(b);
        if (!head) {
            head = tail = newNode;
        } else {
            tail->next = newNode;
            newNode->prev = tail;
            tail = newNode;
        }
    }

    void display() {
        Node* temp = head;
        while (temp) {
            cout << temp->bit;
            temp = temp->next;
        }
        cout << endl;
    }

    BinaryNumber onesComplement() {
        BinaryNumber result;
        Node* temp = head;
        while (temp) {
            result.insertBit(temp->bit == 0 ? 1 : 0);
            temp = temp->next;
        }
        return result;
    }

    BinaryNumber twosComplement() {
        BinaryNumber oneComp = onesComplement();
        Node* temp = oneComp.tail;
        int carry = 1;
        while (temp) {
            int sum = temp->bit + carry;
            temp->bit = sum % 2;
            carry = sum / 2;
            temp = temp->prev;
        }
        return oneComp;
    }

    static BinaryNumber add(BinaryNumber a, BinaryNumber b) {
        BinaryNumber result;
        Node* p = a.tail;
        Node* q = b.tail;
        int carry = 0;

        while (p || q || carry) {
            int sum = carry;
            if (p) {
                sum += p->bit;
                p = p->prev;
            }
            if (q) {
                sum += q->bit;
                q = q->prev;
            }
            Node* newNode = new Node(sum % 2);
            carry = sum / 2;
            newNode->next = result.head;
            if (result.head) result.head->prev = newNode;
            result.head = newNode;
            if (!result.tail) result.tail = newNode;
        }

        return result;
    }
};

int main() {
    BinaryNumber bin1, bin2;
    int n;

    cout << "Enter number of bits for binary number 1: ";
    cin >> n;
    cout << "Enter bits:\n";
    for (int i = 0; i < n; i++) {
        int b;
        cin >> b;
        bin1.insertBit(b);
    }

    cout << "Binary Number 1: ";
    bin1.display();

    BinaryNumber ones = bin1.onesComplement();
    cout << "1's Complement: ";
    ones.display();

    BinaryNumber twos = bin1.twosComplement();
    cout << "2's Complement: ";
    twos.display();

    cout << "\nEnter number of bits for binary number 2: ";
    cin >> n;
    cout << "Enter bits:\n";
    for (int i = 0; i < n; i++) {
        int b;
        cin >> b;
        bin2.insertBit(b);
    }

    cout << "Binary Number 2: ";
    bin2.display();

    BinaryNumber sum = BinaryNumber::add(bin1, bin2);
    cout << "Sum: ";
    sum.display();

    return 0;
}

```

## Sample Output
```
Enter number of bits for binary number 1: 4
Enter bits:
1 0 1 1
Binary Number 1: 1011
1's Complement: 0100
2's Complement: 0101

Enter number of bits for binary number 2: 4
Enter bits:
0 1 1 0
Binary Number 2: 0110
Sum: 10001

```

## Pseudocode
Define Node struct with bit, prev, and next pointers.

Create BinaryNumber class with head and tail pointers.

Implement functions to:

Insert bits into the list.

Display the binary number.

Compute 1’s complement by flipping each bit.

Compute 2’s complement by adding 1 to the 1’s complement.

Add two binary numbers from tail to head, tracking carry.

In main(), input two binary numbers.

Display original, 1’s and 2’s complement of first number.

Add both numbers and display the result.