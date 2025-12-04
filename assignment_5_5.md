# Assignment 25: Evaluate Postfix Expression Using Stack in C++

## Code (C++)
```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

int applyOp(int a, int b, char op){
    switch(op){
        case '+': return a + b;
        case '-': return a - b;
        case '*': return a * b;
        case '/': if (b==0) throw runtime_error("Division by zero");
                  return a / b;
    }
    throw runtime_error("Unknown operator");
}

int evaluatePostfix(const string& exp){
    stack<int> st;
    for(char c : exp){
        if (c==' ') continue;
        if (isdigit(c)){
            st.push(c - '0');
        } else {
            if (st.size() < 2) throw runtime_error("Invalid expression");
            int b = st.top(); st.pop();
            int a = st.top(); st.pop();
            st.push(applyOp(a, b, c));
        }
    }
    if (st.size()!=1) throw runtime_error("Invalid expression");
    return st.top();
}

int main(){
    string exp;
    cout << "Enter postfix expression (single-digit operands): ";
    getline(cin, exp);
    try{
        cout << "Result: " << evaluatePostfix(exp) << "\n";
    } catch(const exception& e){
        cout << "Error: " << e.what() << "\n";
    }
    return 0;
}
```

## Sample Output
```
Enter postfix expression (single-digit operands): 23*54*+9-
Result: 17
```

## Pseudocode
- Scan postfix expression:
  - If digit → push value to stack.
  - If operator → pop two values `a` and `b`, compute `a op b`, push result.
- After scan, top of stack is the result (validate stack size).
