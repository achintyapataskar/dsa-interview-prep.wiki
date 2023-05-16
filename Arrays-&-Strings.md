## How to declare a String in java?

``` java
String s = new String("Hello World");
String s = "Hello world";
```

## Write ALL syntax to declare arrays of fixed size of primitive types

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

## In java, length is a function in an array. True/False ?

False. length is a property in array

``` java
int arr[] = new int[10];
for(int i = 0; i < arr.length; i++) {
  System.out.println(arr[i]);
}
```

## In java, length is a property in strings also. True/False ?

False. length is a function in string.

``` java
String s = ...;
for(int i = 0; i < s.length(); i++) {
  ...
}
```

## This exception is always to be kept in mind when accessing array/string elements.

**ArrayIndexOutOfBoundsException** and **StringIndexOutOfBoundsException**

## Which of these two ways to obtain character at an index in a string is correct in java?
### String s = ...
### 1. `s[i];`
### 2. `s.charAt(i);`

No 2 is correct. No 1 can be used only for arrays.

## What are the two ways to obtain character at an index in a string?



## Coding questions to redo

1. Roman to Integer https://leetcode.com/problems/roman-to-integer/
2. 
