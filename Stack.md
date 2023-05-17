## 1. How to declare a stack variable?

`Stack<type> stackName = new Stack<type>();`

## 2. What is wrong in `Stack<int> intStack = new Stack<int>();`?

The type that goes in stack should always be a Wrapper class type, not a primitive type.

## 3. How will you see the top of the stack without popping it?

`stackVariable.peek()` returns top of stack without popping it.

## 4. What to check for before using `peak()` or `pop()`?

Check if the stack is not empty. Only if it is not empty, continue with these functions.

## 5. How to check if the stack is empty?

`stackName.empty()` returns true for empty stack and false for not empty stack.