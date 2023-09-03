## 1. How to declare a String in java? List with all the Classes/Constructors that can be used. Comment one line about each.

``` java
String s = new String("Hello World"); -- creates new string object every time it is executed

String s = "Hello world"; -- returns same string literal from string pool even for new varaibles

StringBuffer s = new StringBuffer("Hello world"); -- created mutable strings

StringBuffer s = new StringBuffer(String/StringBuffer/StringBuilder/Character[]); -- can use all these in constructor

StringBuilder s = new Stringbuilder("Hello world"); -- creates mutable strings
```

## 2. Write ALL syntax to declare arrays of fixed size of primitive types

``` java
int arr[] = new int[10];
int[] arr = new int[10];
int []arr = new int[10];

char arr[] = new char[10];
char[] arr = new char[10];
char []arr = new char[10];

String arr[] = new String[10];
String[] arr = new String[10];
String []arr = new String[10]'

boolean arr[] = new boolean[10];
```

## 3. In java, length is a function in an array. True/False ?

False. length is a property in array

``` java
int arr[] = new int[10];
for(int i = 0; i < arr.length; i++) {
  System.out.println(arr[i]);
}
```

## 4. In java, length is a property in strings also. True/False ?

False. length is a function in string.

``` java
String s = ...;
for(int i = 0; i < s.length(); i++) {
  ...
}
```

## 5. This exception is always to be kept in mind when accessing array/string elements. 

**ArrayIndexOutOfBoundsException** and **StringIndexOutOfBoundsException**

## 6. Which of these two ways to obtain character at an index in a string is correct in java? `s[i]` or `s.charAt(i)`?

`s.charAt(i)` is correct. `s[i]` can be used only for arrays.

## 7. How many methods exist in java to get substring? Name them all.

There are two methods to get substring in java. `s.substring(startIndex)` and `s.substring(startIndex, lastIndex)`. They are override methods.

## 8. Do the methods in question 7 give `StringIndexOutOfBoundsException` ?

Yes, they do. The values of start and end must be within bounds of string length.

## 9. Which methods are used to check if strings are equal in java? Describe the syntax use of each such method.

`string1.equals(string2)` - compares content of two strings

`string1 == string2` - compares the reference of two strings, not their content.

`string1.compareTo(string2)` - compares two strings lexicoragphically(in dictionary order); returns -1 if first string is smaller, +1 if second string is smaller, and 0 if both strings are equal.(Think of it as if subracting string2 from string1).

## 10. Which data structure will we use if we want an array to which elements can be added to/removed from?

ArrayList.

`ArrayList<String> strList = new ArrayList<String>();`

## 11. Write functions with syntax to do the following in ArrayList: (1) add an element, (2) remove an element, (3) modify an element, (4) remove all elements.

ArrayList<Integer> al = new ArrayList<Integer>();

1. `al.add(1);` adds element at end of arraylist. `al.add(20, 5000);` adds element 5000 at position 20 in arraylist.

2. `remove(Object o)` removes first occurrence of object o; `remove(index);` remove element at index.

3. `set(int position, Element newValue);` is used to set newValue at element in position.

## 12. How to sort an array list in both ascending, and descending orders? Give syntax.

Using methods of the Collection class.

`sort()` is used to sort in ascending order. `Collections.sort(listName)`;

`reverseOrder()` is used to sort in descending order. `Collections.sort(listName, Collections.reverseOrder());`

Make sure that listName is an array list.

## 13. String literals are created newly in Java. True/False

False. String literals are searched for in the 'string constants pool' first. If they are not found there, then new literal is created.

***

## 14. Write examples to accomplish the following with String functions. Write full examples, and also mention which method alters the string.

### a. split a string
### b. remove spaces from ends of string
### c. get a substring from a string
### d. check if a substring exists in a string
### e. replace a substring in a string
### f. get index of a character or substring
### g. change case of a string
### h. check if two strings are equal(list all methods)

### Answers

a. `String[] strArray = str.split(",");` does not alter string;

b. `String s = str.trim();` does not alter string;

c. `String subs = str.substring(beginIndex, endIndex);` `String subs = str.substring(beginIndex);`  does not alter string

d. `boolean hasSubstring = str.contains(str2)`; does not alter string

e. `String newString = s.replace(old, new)`; does not alter string

f. `Integer index = str.getIndex(substring);` does not alter string

g. `String lowerCase = str.toLowerCase(); String upperCase = str.toUpperCase();` does not alter string

h. `boolean isEq = s1.equals(s2); // compares content boolean isEq = s1 == s2; // compares only objects not content || Integer isEq = s1.compareTo(s2) // compares content 0(equal), -1(s1<s2), +1(s1>s2)`

***

## 15. How will you add/delete elements to an array in java?

You can't add/delete elements from an array in java. Arrays are immutable in java.

## 16. Why was LinkedList class deprecated and which class has replaced it now? How does this new class improve performance?

LinkedList was deprecated due to its poor performance owning to the fact that node address, and value both are stored in heap memory.

Sun MS created ArrayList to replace LinkedList with node address stored in Associative memory, and value stored in heap memory.

## 17. Write methods of ArrayList to iterate through using Listiterator.

```java
List l = new ArrayList();
ListIterator li = l.getIterator();
while(li.hasNext()) {
   System.out.println(li.next());
}
```
## 18. Write important StringTokenizermethods

```java
StringTokenizer st = new StringTokenizer(String);
int number_of_tokens = st.countTokens();
while(st.hasMoreTokens()) {
  String tok = st.nextToken();
  SOP(tok);
}
```

## 19. Explain how comparator interface works and write an example of it.

A. Comparator is used in the sort method. `Collections.sort(toSortArray, comparatorObject)`. This comparator object needs to implement the Comparator Interface which can be done as follows:

```java
class MyComparator implements Comparator<Integer> {
  public int compare(Integer a, Integer b) {
    return a - b;
    //compare function returns -ve if a is to be put before b; positive if b is to be put before a; and negative if both are equal.
  }
}
```

## 20. Write a java program to sort an array list of integers using in-built sort method, but all numbers greater than 200 must appear first in sorted order, and others must follow, also in sorted order.

A. 
```java
Collections.sort(myList, (a, b) -> {
  if(a >= 200 && b < 200) return -1;
  if(b >= 200 && a < 200) return +1;
  return a - b;
});
```

***
***
## Coding questions to redo

1. Roman to Integer https://leetcode.com/problems/roman-to-integer/
> Try with switch case within switch case.
> See latest submission.
2. Longest Common Prefix https://leetcode.com/problems/longest-common-prefix
> Try with binary search once.
> See latest submission which does not use sorting. Only letters analysis.
> Try to reduce the number of things that need to be monitored to check state of the task your code is performing.
> In this particular case, an index of last common character in all strings is sufficient to solve the problem.
3. Distance between same letters https://leetcode.com/problems/check-distances-between-same-letters/
> Write code as neat, and clean as possible.
> It will be challenging to see which data structures will be best suited for the job.
4. Events have conflict https://leetcode.com/problems/determine-if-two-events-have-conflict/
> Question is lot more challenging to get right the first time.
> Check if you have written all your cases.
5. Find the town judge https://leetcode.com/problems/find-the-town-judge
> Read the question properly. Plan your entire approach in advance(keeping code in mind and on paper) and then only proceed to begin coding. Reduce extraneous syntax if possible.
6. Longest Increasing Continous Subsequence https://leetcode.com/problems/longest-continuous-increasing-subsequence/
> Mind the edge cases.
> Make good use of flags.
7. Summary ranges https://leetcode.com/problems/summary-ranges
> when comparing two wrapper class numbers it is better to use subtraction.
> when iterating over an arraylist type of data structure, it is best to mention `i` in your loop variable. eg. start index is `si` and last index is `li`
> before exiting the loop, always check if you have incremented/decremented the loop variable or not.
> try to print out the output by yourself in the required format instead of returning the answer string. It is a good exercise.
8. Equivalent dominoes pairs https://leetcode.com/problems/number-of-equivalent-domino-pairs
> This problem is much harder than it looks.
> This is one of those typical cases in which the straight forward approach that comes to mind gives you a TLE. The hint is to take a look at the restrictions, and prepare some metadata that can help in faster processing.
> Be careful of what expression you use. Sometimes you just go with what algorithm is in your head and it ends up being not what the code does. Practice will help to minimise this problem I think. Always think if this expression actually does what you intend it to do. Start with a simple, localized test case; add complexity to it as required.
> Also, check out the commented out solution you have put on leetcode. It was the inspiration behind the actual solution.
9. Distance in circular array https://leetcode.com/problems/shortest-distance-to-target-string-in-a-circular-array/
> We often use variables in a combination in expressions to try and get the result of something we are thinking in plain english. It will help to know what is the exact value of the variable(make up a small situation on the spot to get the numbers.)
10. Spellcheck https://leetcode.com/problems/vowel-spellchecker/
> Think of how you can reduce vowel check operations. Think of all operations that you will be doing, and which one you can optimize before you can start coding.