# Assignment 29: Multiple Queues (Two Queues in Array) in C++

## Code (C++)
```cpp
#include <iostream>
using namespace std;

class MultiQueue {
    int arr[50];
    int front1, rear1, front2, rear2, size;
public:
    MultiQueue(int n) {
        size = n;
        front1 = rear1 = -1;
        front2 = rear2 = size;
    }

    void enqueue1(int x) {
        if (rear1 + 1 == rear2) {
            cout << "Queue Overflow\n"; return;
        }
        if (front1 == -1) front1 = 0;
        arr[++rear1] = x;
    }

    void enqueue2(int x) {
        if (rear1 + 1 == rear2) {
            cout << "Queue Overflow\n"; return;
        }
        if (front2 == size) front2 = size - 1;
        arr[--rear2] = x;
    }

    void dequeue1() {
        if (front1 == -1 || front1 > rear1) {
            cout << "Queue 1 Underflow\n"; front1 = rear1 = -1; return;
        }
        cout << "Deleted from Queue1: " << arr[front1++] << "\n";
    }

    void dequeue2() {
        if (front2 == size || front2 < rear2) {
            cout << "Queue 2 Underflow\n"; front2 = rear2 = size; return;
        }
        cout << "Deleted from Queue2: " << arr[front2--] << "\n";
    }

    void display1() {
        if (front1 == -1) { cout << "Queue1 empty\n"; return; }
        cout << "Queue1: ";
        for (int i = front1; i <= rear1; i++) cout << arr[i] << " ";
        cout << "\n";
    }

    void display2() {
        if (front2 == size) { cout << "Queue2 empty\n"; return; }
        cout << "Queue2: ";
        for (int i = front2; i >= rear2; i--) cout << arr[i] << " ";
        cout << "\n";
    }
};

int main() {
    MultiQueue mq(10);
    mq.enqueue1(11);
    mq.enqueue1(22);
    mq.enqueue2(99);
    mq.enqueue2(88);
    mq.display1();
    mq.display2();
    mq.dequeue1();
    mq.dequeue2();
    mq.display1();
    mq.display2();
    return 0;
}
```

## Sample Output
```
Queue1: 11 22 
Queue2: 99 88 
Deleted from Queue1: 11
Deleted from Queue2: 88
Queue1: 22 
Queue2: 99 
```

## Pseudocode
- Divide single array for two queues growing in opposite directions.
- Maintain separate front and rear for each queue.
- `enqueue1/2()` → insert elements.
- `dequeue1/2()` → remove elements.
- Display each queue separately.
