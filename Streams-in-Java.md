## 1. Write code to create a stream from java array.

Stream.of(yourArrayVariable);

## 2. What are streams?

Streams are wrappers on collections that support functional-style programming.

## 3. Streams can change underlying data. T/F ?

False. Streams cannot modify underlying data. They only read data from collection.

## 4. What is a terminal operation. Give examples.

A terminal operation is one in which the stream is considered consumed. No further stream operations are allowed after this. These functions return other than stream type of data.
eg. forEach(), collect().

## 5. What is a flat map?

## 6. What is short-circuiting?

Short-circuiting means limiting a stream. It is an operation which can even convert an infinite stream into a finite one.

## 7. A lambda expression can contain which of the following? a. name b. return type c. return statement d. curly braces around code block e. curly braces around parameter value f. parameter type g. access-modifier 

a. Can't Contain
b. Can't contain
c. can contain, but then curly braces are compulsory. if curly braces are being used, we have to have return statement.
d. required only if return statement, or more than one line of code is present.
e. required only if more than one parameter is present
f. not required if compiler can guess type.
g. can't contain

## 8. What is the restriction on an interface that uses `@FunctionalInterface` annotation?

A. It becomes a functional interface, which by definition can contain only one method and even that has to be abstract.

## 9. Concise code can be written for multithreading in Java which uses lambda expressions. The interface useful for this is _____

A. Runnable. It is also a `@FuncitonalInterface`.