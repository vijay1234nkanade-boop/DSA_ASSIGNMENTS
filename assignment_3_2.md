# Assignment 12: Ticket Reservation System for Galaxy Multiplex in C++

## Code (C++)
```cpp
#include <iostream>
#include <cstdlib>
using namespace std;

class Node {
public:
    int seatNo;
    bool booked;
    Node* next;
    Node* prev;
    Node(int s) {
        seatNo = s;
        booked = false;
        next = prev = NULL;
    }
};

class Row {
public:
    Node* head;
    Row() {
        head = NULL;
    }

    void createSeats() {
        Node* last = NULL;
        for (int i = 1; i <= 8; i++) {
            Node* newNode = new Node(i);
            if (!head) {
                head = newNode;
                head->next = head;
                head->prev = head;
                last = head;
            } else {
                newNode->prev = last;
                newNode->next = head;
                last->next = newNode;
                head->prev = newNode;
                last = newNode;
            }
        }
    }

    void randomBookings() {
        int count = rand() % 5 + 1;
        for (int i = 0; i < count; i++) {
            int seat = rand() % 8 + 1;
            Node* t = head;
            for (int j = 1; j < seat; j++) t = t->next;
            t->booked = true;
        }
    }

    void displaySeats() {
        Node* t = head;
        cout << "Seats: ";
        do {
            cout << "[" << t->seatNo << (t->booked ? ":X" : ":O") << "] ";
            t = t->next;
        } while (t != head);
        cout << endl;
    }

    void bookSeats(int n) {
        for (int i = 0; i < n; i++) {
            int seat;
            cout << "Enter seat number to book (1-8): ";
            cin >> seat;
            if (seat < 1 || seat > 8) {
                cout << "Invalid seat number.\n";
                i--;
                continue;
            }
            Node* t = head;
            for (int j = 1; j < seat; j++) t = t->next;
            if (t->booked) {
                cout << "Seat already booked!\n";
                i--;
            } else {
                t->booked = true;
                cout << "Seat " << seat << " booked successfully.\n";
            }
        }
    }

    void cancelBooking(int seat) {
        if (seat < 1 || seat > 8) {
            cout << "Invalid seat number.\n";
            return;
        }
        Node* t = head;
        for (int j = 1; j < seat; j++) t = t->next;
        if (!t->booked) {
            cout << "Seat not booked yet.\n";
        } else {
            t->booked = false;
            cout << "Seat " << seat << " booking canceled.\n";
        }
    }
};

int main() {
    Row rows[8];
    for (int i = 0; i < 8; i++) {
        rows[i].createSeats();
        rows[i].randomBookings();
    }

    int choice;
    do {
        cout << "\n--- Galaxy Multiplex Ticket Reservation ---\n";
        cout << "1. Display Seat Availability\n2. Book Seats\n3. Cancel Booking\n0. Exit\nEnter choice: ";
        cin >> choice;

        switch (choice) {
            case 1:
                for (int i = 0; i < 8; i++) {
                    cout << "Row " << i + 1 << ": ";
                    rows[i].displaySeats();
                }
                break;
            case 2: {
                int rowNo, numSeats;
                cout << "Enter row number (1-8): ";
                cin >> rowNo;
                if (rowNo < 1 || rowNo > 8) {
                    cout << "Invalid row number.\n";
                    break;
                }
                cout << "Enter number of seats to book: ";
                cin >> numSeats;
                rows[rowNo - 1].bookSeats(numSeats);
                break;
            }
            case 3: {
                int rowNo, seatNo;
                cout << "Enter row number (1-8): ";
                cin >> rowNo;
                cout << "Enter seat number to cancel (1-8): ";
                cin >> seatNo;
                if (rowNo < 1 || rowNo > 8) {
                    cout << "Invalid row number.\n";
                    break;
                }
                rows[rowNo - 1].cancelBooking(seatNo);
                break;
            }
            case 0:
                cout << "Exiting...\n";
                break;
            default:
                cout << "Invalid choice.\n";
        }
    } while (choice != 0);
    return 0;
}
```

## Sample Output
```
--- Galaxy Multiplex Ticket Reservation ---
1. Display Seat Availability
2. Book Seats
3. Cancel Booking
0. Exit
Enter choice: 1
Row 1: Seats: [1:O] [2:X] [3:O] [4:O] [5:X] [6:O] [7:O] [8:O]
Row 2: Seats: [1:O] [2:O] [3:X] [4:O] [5:O] [6:X] [7:O] [8:O]

Enter choice: 2
Enter row number (1-8): 1
Enter number of seats to book: 2
Enter seat number to book (1-8): 3
Seat 3 booked successfully.
Enter seat number to book (1-8): 6
Seat 6 booked successfully.

Enter choice: 3
Enter row number (1-8): 1
Enter seat number to cancel (1-8): 3
Seat 3 booking canceled.
```

## Pseudocode
Create 8 rows using doubly circular linked lists (8 seats each).

Randomly mark some seats as booked.

Display seat availability (X = booked, O = available).

Allow customers to book seats in any row.

Allow cancellation of booked seats.

Continue until the user exits.