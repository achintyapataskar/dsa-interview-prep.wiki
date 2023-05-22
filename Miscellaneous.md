## Coding questions
1. Palindrome number https://leetcode.com/problems/palindrome-number/
2. Roman to Integer https://leetcode.com/problems/roman-to-integer/
3. Longest Common Prefix https://leetcode.com/problems/longest-common-prefix

## Notes to self

1. The best way to name a flag is to tell what condition it is on the lookout for. eg. if you want to know if in an internal loop, a pattern break has happened, use a boolean flag that sets itself false on the pattern break. Then break out of the internal loop.

2. Don't use the `if(!someBooleanVariable) {...}` construct in java. Java has boolean variables, so u can just use `someBooleanVariable == false`.

3. When you are manipulating multiple arrays in a single loop, try to write BoundConditions in the for loop condition for each array. This way, they will keep the loop clean and there will be centralized conditions

4. When iterating over an arraylist type of data structure, it is best to mention `i` in your loop variable. eg. start index is `si` and last index is `li`

5. Before exiting the loop, always check if you have incremented/decremented the loop variable or not.