# Assignment 22: Infix to Postfix Conversion Using Stack (Step-by-Step) in C++

## Code (C++)
```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

int prec(char op){
    if(op=='^') return 3;
    if(op=='*' || op=='/') return 2;
    if(op=='+' || op=='-') return 1;
    return 0;
}
bool isRightAssoc(char op){ return op=='^'; }
bool isOperator(char c){ return c=='+'||c=='-'||c=='*'||c=='/'||c=='^'; }

void showState(const string& processed, const string& output, stack<char> st){
    // print a copy (stack by value)
    string s;
    while(!st.empty()){ s.push_back(st.top()); st.pop(); }
    // s currently has top->bottom; display as [bottom ... top]
    string rev(s.rbegin(), s.rend());
    cout << "Processed: " << processed << " | Output: " << output << " | Stack: [" << rev << "]\n";
}

string infixToPostfixStepByStep(const string& exp){
    stack<char> st;
    string out, processed;

    for(char c : exp){
        if (c==' ') continue;
        processed.push_back(c);
        if (isalnum(c)){
            out.push_back(c);
            showState(processed, out, st);
        } else if (c=='('){
            st.push(c);
            showState(processed, out, st);
        } else if (c==')'){
            while(!st.empty() && st.top()!='('){
                out.push_back(st.top()); st.pop();
            }
            if(!st.empty()) st.pop(); // remove '('
            showState(processed, out, st);
        } else if (isOperator(c)){
            while(!st.empty() && isOperator(st.top()) &&
                  (prec(st.top()) > prec(c) || (prec(st.top())==prec(c) && !isRightAssoc(c)))){
                out.push_back(st.top()); st.pop();
            }
            st.push(c);
            showState(processed, out, st);
        }
    }
    while(!st.empty()){
        out.push_back(st.top()); st.pop();
    }
    showState(processed, out, st);
    return out;
}

int main(){
    string exp;
    cout << "Enter infix expression: ";
    getline(cin, exp);
    string postfix = infixToPostfixStepByStep(exp);
    cout << "Postfix: " << postfix << "\n";
    return 0;
}
```

## Sample Output
```
Enter infix expression: a-b*c-d/e+f
Processed: a | Output: a | Stack: []
Processed: a- | Output: a | Stack: [-]
Processed: a-b | Output: ab | Stack: [-]
Processed: a-b* | Output: ab | Stack: [-*]
Processed: a-b*c | Output: abc | Stack: [-*]
Processed: a-b*c- | Output: abc* | Stack: [- -]
Processed: a-b*c-d | Output: abc*-d | Stack: [-]
Processed: a-b*c-d/ | Output: abc*-d | Stack: [-/]
Processed: a-b*c-d/e | Output: abc*-de | Stack: [-/]
Processed: a-b*c-d/e+ | Output: abc*-de/ | Stack: [+]
Processed: a-b*c-d/e+f | Output: abc*-de/f | Stack: [+]
Processed: a-b*c-d/e+f | Output: abc*-de/f+ | Stack: []
Postfix: abc*-de/f+
```

## Pseudocode
- For each token in infix:
  - If operand → append to output.
  - If '(' → push to stack.
  - If ')' → pop to output until '('.
  - If operator `op`:
    - While stack top has operator with higher precedence, or equal precedence and `op` is left-associative, pop to output.
    - Push `op`.
- After scan, pop remaining operators to output.
- Print state (processed, output, stack) after each token for step-by-step trace.
