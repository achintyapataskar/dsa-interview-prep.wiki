# 0-1 Knapsack problem
## Given and array or items, with each one having a weight and value and a knapsack of particular capacity. Find the maximum value that can be held in the knapsack if total weight of all items picked cannot exceed the capacity of the knapsack.

### Part 0. The preamble; variable declarations.

```java
List<Integer> value, weight;

value = Arrays.asList(1, 4, 5, 7);
weight= Arrays.asList(1, 3, 4, 5);

//two arrays or lists to store value and weight of each object

Integer capacity;
//the total capacity of the knapsack. this can be zero.

public Integer maxProfit(Integer n, Integer capacity);
//this function returns our answer. i.e. given the number of objects, and capacity of the knapsack
//I am considering that the items arrays given are global which is why I am not passing them in the arguments.
//However, if this is not the case, we will have to pass arguments of those arrays in the arguments as well.

//Understand all the steps in this one problem very carefully, all other problems are variations of steps of these.
```
### Part 1. Write a recursive solution

Problems which are based on DP are based on recursion. DP, in fact, is nothing but optimized recursion.
The key step is the recursion, not the optimization.
It is easy to optimize results once we have a recursive solution.
We need a recursive solution because we have to try out all possibilities, we have to take one element find the answer, and then not take it and find the answer again.
Then compare the two, and add the optimum answer to our final answer.

```java
    public Integer maxProfit(Integer n, Integer capacity) {

//Function signatures are extremely important to consider in recursive function calls.
//In recursive functions, think of the values being passed to evaluate smaller sub-problems.
//You have to think 'the solution to which smaller problem will be helpful', but before that, you must consider the other part of the problem: the current case.
//In this case, n is the number of elements that we are considering, but it means different in the function signature.
//In the signature, it is the current problem i.e. just the last element of the array, and the current capacity of the knapsack.
        if(capacity == 0 || n < 0) {
//base condition:- it is the smallest sub-problem that needs to be solved.
//this should be the first thing that you think of in any problem of recursion.
//Always consider all cases that can occur, and also think deeply about the actual answer that must be returned in your smallest sub-problem
//Here, the smallest case is when capacity of our knapsack is zero, OR the number of items given to us are zero.
//It might help in some cases to just come down to smallest case progressively from a larger case to see if the value we return in
//the smallest case is right or not.
            return 0;
        }
        if(capacity < weight.get(n)) {
            return maxProfit(n - 1, capacity);
        }
        return max(value.get(n) + maxProfit(n - 1, capacity - weight.get(n)), maxProfit(n - 1, capacity));
    }
```
