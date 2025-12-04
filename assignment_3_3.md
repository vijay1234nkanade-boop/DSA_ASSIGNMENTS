# Assignment 13: Appointment Scheduling System Using Linked List in C++

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Appointment {
    int startTime;
    int endTime;
    Appointment* next;
    Appointment(int start, int end) {
        startTime = start;
        endTime = end;
        next = nullptr;
    }
};

class Schedule {
    Appointment* head;
    const int dayStart = 9;
    const int dayEnd = 17;
    const int minDuration = 1;
    const int maxDuration = 2;

public:
    Schedule() {
        head = nullptr;
    }

    void displayAvailableSlots() {
        int current = dayStart;
        Appointment* temp = head;
        cout << "Available Slots:\n";
        while (current < dayEnd) {
            if (!temp || current < temp->startTime) {
                int nextStart = temp ? temp->startTime : dayEnd;
                for (int t = current; t + minDuration <= nextStart; t++) {
                    if (t + minDuration <= nextStart && t + minDuration <= dayEnd)
                        cout << t << ":00 to " << t + minDuration << ":00\n";
                }
                current = nextStart;
            } else {
                current = temp->endTime;
                temp = temp->next;
            }
        }
    }

    bool isSlotAvailable(int start, int end) {
        if (start < dayStart || end > dayEnd || end - start < minDuration || end - start > maxDuration)
            return false;
        Appointment* temp = head;
        while (temp) {
            if (!(end <= temp->startTime || start >= temp->endTime))
                return false;
            temp = temp->next;
        }
        return true;
    }

    void bookAppointment(int start, int end) {
        if (!isSlotAvailable(start, end)) {
            cout << "Invalid or overlapping slot.\n";
            return;
        }
        Appointment* newApp = new Appointment(start, end);
        if (!head || start < head->startTime) {
            newApp->next = head;
            head = newApp;
            cout << "Appointment booked.\n";
            return;
        }
        Appointment* temp = head;
        while (temp->next && temp->next->startTime < start)
            temp = temp->next;
        newApp->next = temp->next;
        temp->next = newApp;
        cout << "Appointment booked.\n";
    }

    void cancelAppointment(int start, int end) {
        if (!head) {
            cout << "No appointments to cancel.\n";
            return;
        }
        if (head->startTime == start && head->endTime == end) {
            Appointment* temp = head;
            head = head->next;
            delete temp;
            cout << "Appointment canceled.\n";
            return;
        }
        Appointment* temp = head;
        while (temp->next) {
            if (temp->next->startTime == start && temp->next->endTime == end) {
                Appointment* toDelete = temp->next;
                temp->next = toDelete->next;
                delete toDelete;
                cout << "Appointment canceled.\n";
                return;
            }
            temp = temp->next;
        }
        cout << "Appointment not found.\n";
    }

    void sortAppointments() {
        for (Appointment* i = head; i && i->next; i = i->next) {
            for (Appointment* j = i->next; j; j = j->next) {
                if (i->startTime > j->startTime) {
                    swap(i->startTime, j->startTime);
                    swap(i->endTime, j->endTime);
                }
            }
        }
        cout << "Appointments sorted by time.\n";
    }

    void pointerSort() {
        if (!head || !head->next) return;
        Appointment* sorted = nullptr;
        while (head) {
            Appointment* curr = head;
            head = head->next;
            if (!sorted || curr->startTime < sorted->startTime) {
                curr->next = sorted;
                sorted = curr;
            } else {
                Appointment* temp = sorted;
                while (temp->next && temp->next->startTime < curr->startTime)
                    temp = temp->next;
                curr->next = temp->next;
                temp->next = curr;
            }
        }
        head = sorted;
        cout << "Appointments sorted using pointer manipulation.\n";
    }

    void displayAppointments() {
        Appointment* temp = head;
        cout << "Scheduled Appointments:\n";
        while (temp) {
            cout << temp->startTime << ":00 to " << temp->endTime << ":00\n";
            temp = temp->next;
        }
    }
};

int main() {
    Schedule s;
    int choice;
    do {
        cout << "\n--- Appointment Scheduler ---\n";
        cout << "1. Display Available Slots\n2. Book Appointment\n3. Cancel Appointment\n4. Sort by Time\n5. Pointer Sort\n6. Display Appointments\n0. Exit\nEnter choice: ";
        cin >> choice;
        switch (choice) {
            case 1:
                s.displayAvailableSlots();
                break;
            case 2: {
                int start, end;
                cout << "Enter start time (hour): ";
                cin >> start;
                cout << "Enter end time (hour): ";
                cin >> end;
                s.bookAppointment(start, end);
                break;
            }
            case 3: {
                int start, end;
                cout << "Enter start time (hour): ";
                cin >> start;
                cout << "Enter end time (hour): ";
                cin >> end;
                s.cancelAppointment(start, end);
                break;
            }
            case 4:
                s.sortAppointments();
                break;
            case 5:
                s.pointerSort();
                break;
            case 6:
                s.displayAppointments();
                break;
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
--- Appointment Scheduler ---
1. Display Available Slots
2. Book Appointment
3. Cancel Appointment
4. Sort by Time
5. Pointer Sort
6. Display Appointments
0. Exit
Enter choice: 2
Enter start time (hour): 10
Enter end time (hour): 11
Appointment booked.

Enter choice: 6
Scheduled Appointments:
10:00 to 11:00

Enter choice: 1
Available Slots:
9:00 to 10:00
11:00 to 12:00
...

Enter choice: 3
Enter start time (hour): 10
Enter end time (hour): 11
Appointment canceled.

```

## Pseudocode
Define Appointment struct with start and end time.

Create Schedule class with head pointer and time constraints.

Implement operations:

Display available slots based on gaps between appointments.

Book appointment if within limits and non-overlapping.

Cancel appointment by matching start and end time.

Sort appointments by time using data swapping.

Sort appointments using pointer manipulation.

In main(), present menu for user interaction.

Loop until user exits.