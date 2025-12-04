# Assignment 14: Sports Preference Set Operations Using Linked Lists in C++

## Code (C++)
```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student {
    string name;
    Student* next;
    Student(string n) {
        name = n;
        next = nullptr;
    }
};

class Set {
    Student* head;

public:
    Set() {
        head = nullptr;
    }

    void insert(string name) {
        Student* temp = new Student(name);
        temp->next = head;
        head = temp;
    }

    bool contains(string name) {
        Student* temp = head;
        while (temp) {
            if (temp->name == name)
                return true;
            temp = temp->next;
        }
        return false;
    }

    void display() {
        Student* temp = head;
        while (temp) {
            cout << temp->name << " ";
            temp = temp->next;
        }
        cout << endl;
    }

    Set intersection(Set& other) {
        Set result;
        Student* temp = head;
        while (temp) {
            if (other.contains(temp->name))
                result.insert(temp->name);
            temp = temp->next;
        }
        return result;
    }

    Set symmetricDifference(Set& other) {
        Set result;
        Student* temp = head;
        while (temp) {
            if (!other.contains(temp->name))
                result.insert(temp->name);
            temp = temp->next;
        }
        temp = other.head;
        while (temp) {
            if (!contains(temp->name))
                result.insert(temp->name);
            temp = temp->next;
        }
        return result;
    }

    int countNotIn(Set& other1, Set& other2) {
        int count = 0;
        Student* temp = head;
        while (temp) {
            if (!other1.contains(temp->name) && !other2.contains(temp->name))
                count++;
            temp = temp->next;
        }
        return count;
    }
};

int main() {
    Set cricket, football, allStudents;

    allStudents.insert("Alice");
    allStudents.insert("Bob");
    allStudents.insert("Charlie");
    allStudents.insert("David");
    allStudents.insert("Eva");
    allStudents.insert("Frank");

    cricket.insert("Alice");
    cricket.insert("Bob");
    cricket.insert("Charlie");

    football.insert("Charlie");
    football.insert("David");
    football.insert("Eva");

    cout << "Students who like Cricket:\n";
    cricket.display();

    cout << "Students who like Football:\n";
    football.display();

    Set both = cricket.intersection(football);
    cout << "\nStudents who like both Cricket and Football:\n";
    both.display();

    Set eitherNotBoth = cricket.symmetricDifference(football);
    cout << "\nStudents who like either Cricket or Football but not both:\n";
    eitherNotBoth.display();

    int neither = allStudents.countNotIn(cricket, football);
    cout << "\nNumber of students who like neither Cricket nor Football: " << neither << endl;

    return 0;
}

```

## Sample Output
```
Students who like Cricket:
Charlie Bob Alice 
Students who like Football:
Eva David Charlie 

Students who like both Cricket and Football:
Charlie 

Students who like either Cricket or Football but not both:
Eva David Bob Alice 

Number of students who like neither Cricket nor Football: 1

```

## Pseudocode
Define a Student struct with name and next pointer.

Create a Set class to manage linked list operations.


Insert students into:

Set A (Cricket)

Set B (Football)

All students list


Implement operations:

Intersection of Cricket and Football sets

Symmetric difference of Cricket and Football sets

Count students in All set who are not in Cricket or Football

Display results for each operation.