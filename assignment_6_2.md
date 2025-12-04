# Assignment 27: Pizza Parlour Order System Using Circular Queue in C++

## Code (C++)
```cpp
#include <iostream>
using namespace std;

class CircularQueue {
    int front, rear, size, *queue, count;
public:
    CircularQueue(int n) {
        size = n;
        queue = new int[size];
        front = rear = -1;
        count = 0;
    }

    bool isFull() { return count == size; }
    bool isEmpty() { return count == 0; }

    void placeOrder(int orderId) {
        if (isFull()) {
            cout << "Order queue is full! Cannot accept new orders.\n";
            return;
        }
        if (isEmpty()) front = 0;
        rear = (rear + 1) % size;
        queue[rear] = orderId;
        count++;
        cout << "Order " << orderId << " placed successfully.\n";
    }

    void serveOrder() {
        if (isEmpty()) {
            cout << "No orders to serve.\n";
            return;
        }
        cout << "Serving Order: " << queue[front] << "\n";
        front = (front + 1) % size;
        count--;
        if (count == 0) front = rear = -1;
    }

    void displayOrders() {
        if (isEmpty()) {
            cout << "No pending orders.\n";
            return;
        }
        cout << "Orders in Queue: ";
        for (int i = 0; i < count; i++)
            cout << queue[(front + i) % size] << " ";
        cout << "\n";
    }
};

int main() {
    int n;
    cout << "Enter maximum number of orders: ";
    cin >> n;
    CircularQueue cq(n);
    int choice, id;
    while (true) {
        cout << "\n1. Place Order\n2. Serve Order\n3. Display Orders\n0. Exit\nEnter choice: ";
        cin >> choice;
        if (choice == 1) {
            cout << "Enter Order ID: ";
            cin >> id;
            cq.placeOrder(id);
        } else if (choice == 2) cq.serveOrder();
        else if (choice == 3) cq.displayOrders();
        else if (choice == 0) break;
        else cout << "Invalid choice.\n";
    }
    return 0;
}
```

## Sample Output
```
Enter maximum number of orders: 3
1. Place Order
2. Serve Order
3. Display Orders
0. Exit
Enter choice: 1
Enter Order ID: 101
Order 101 placed successfully.
Enter choice: 1
Enter Order ID: 102
Order 102 placed successfully.
Enter choice: 3
Orders in Queue: 101 102
Enter choice: 2
Serving Order: 101
Enter choice: 3
Orders in Queue: 102
```

## Pseudocode
- Use circular queue with `front`, `rear`, `count`, and `size`.
- `placeOrder()` → enqueue order ID at rear.
- `serveOrder()` → dequeue from front.
- `displayOrders()` → print all current orders circularly.
