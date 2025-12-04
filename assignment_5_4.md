# Assignment 24: Check Balanced Parentheses Using Stack in C++

## Code (C++)
```cpp
#include <iostream>
#include <stack>
#include <string>
using namespace std;

bool isPair(char open, char close){
    return (open=='(' && close==')') ||
           (open=='{' && close=='}') ||
           (open=='[' && close==']');
}

bool isBalanced(const string& s){
    stack<char> st;
    for(char c : s){
        if (c=='(' || c=='{' || c=='[') st.push(c);
        else if (c==')' || c=='}' || c==']'){
            if (st.empty() || !isPair(st.top(), c)) return false;
            st.pop();
        }
    }
    return st.empty();
}

int main(){
    string s;
    cout << "Enter string with brackets: ";
    getline(cin, s);
    cout << (isBalanced(s) ? "Balanced" : "Not Balanced") << "\n";
    return 0;
}
```

## Sample Output
```
Enter string with brackets: {[()]}()
Balanced
```

## Pseudocode
- For each character:
  - If opening bracket → push to stack.
  - If closing bracket → if stack empty or top doesn't match → not balanced; else pop.
- After scan, if stack empty → balanced; else not balanced.
