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

A. It becomes a functional interface, which by definition can contain only one abstract method, and the other methods have to be either default or static.

## 9. Concise code can be written for multithreading in Java which uses lambda expressions. The interface useful for this is _____

A. Runnable. It is also a `@FuncitonalInterface`.

## 10. In an interface in Java, a method can only by `public abstract`. T/F ?

A. False. Since java 8, methods can also be `default` and `static`.

## 11. What are the other names for a default method in an interface?

A. Virtual Extension | Defender Method.

## 12. What is the use of default methods in interfaces?

A. A default method is used in interface to extend its functionality without affecting already existing implementations. It needs a default or dummy body in the interface.

## 13. A default method can exist within a class also. T/F?

A. False. A default method can exist only in an interface. If you put it in a class, you will get a syntax error.

## 14. Write the output of the following code.

```java
public interface Interf {
  void m1();
  default hashCode() {
    System.out.println("This is hashcode method.");
  }
}
class Test implements Interf {
  void m1() {
   System.out.println("Implemented m1 method");
  }
  public static void main(String args[]) {
    Test t1 = new Test();
    t1.hashCode();
  }
}
```

A. Compilation error. hashCode is a final method of Object class, it cannot be overriden.

## 15. In an interface, static methods need to be called by prefacing with Interface name. T/F?

A. True. static methods in interface are to be treated as static methods in classes. They are invoked with Interface name, and if they have
```java
public static void main(String args[]) {}
``` 
they can even be executed without any class at all.

## 16. Why are static methods now allowed in java 8?

A. To be able to add utility methods without creating expensive classes.

## 17. Write some predefined functional interfaces, with one line explanation and small code sample.

A. Predicate -- uses lambda expression to check if parameters evaluate to true or false -- has only one method `boolean test(T t)`
```java
Predicate<Integer> isEven = n->n%2==0;
isEven.test(5);//false
isEven.test(8);//true
```

## 18. Write the names of three methods used to join Predicate objects.

A. and(), or(), and negate()

## 19. Write the declaration of Function pre-defined predicate.

A. 
```java
public interface Function<T, R> {
  public R apply(T t);
}
```

## 20. The difference between Consumer and Function is: _____

A. Function requires a return type, but consumer doesn't. Consumer is to be used with those lambda expressions which don't need to return anything.
