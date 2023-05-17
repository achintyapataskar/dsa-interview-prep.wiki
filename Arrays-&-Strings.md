## 1. How to declare a String in java?

``` java
String s = new String("Hello World");
String s = "Hello world";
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

## Coding questions to redo

1. Roman to Integer https://leetcode.com/problems/roman-to-integer/
2. 
