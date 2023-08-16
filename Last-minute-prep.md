## 1. Write the package name for JUnit.

A. org.junit.*; org.junit.Assert.*;

## 2. Write annotations for executing before and after class. Which one of these should be static, and which one should be non-static?

A. `@BeforeClass` and `@AfterClass`. Both have to be static.

## 3. How will you test that a method must execute in given time?

A. `Test(timeout=1000)` time is in milliseconds.

## 4. How will you test that a method throws an exception?

A. `Test(expected = NullPointerException.class)` use this annotation.

## 5. What was the improvement done for HashMap in java 8? This has made worst case implementation of hashmap go from _____ to _____

A. When a bucket grows beyond a certain threshold in HashMap, java automatically converts the link list on that node to a balanced binary tree. These are faster operations.

`O(n)` to `O(log n)`
## 6. Explain internal working of a hashmap.

A. Hashmap is a list of heads of link lists. When an entry is made into hashmap, hash value of key is calculated which is usually a very big integer, and this needs to be shortened to map it to a link-list/bucket in the hash map. Then, this <key, value> pair is sent to be added into the list of that head. When a get operation is done, hash value of key is calculated, index is calculated and then we iterate through the link-list till we encounter the the match. This match is then returned.

## 7. Does hashmap allow null as key?

yes, it does. and its hashcode is always zero.

## 8. Which is true for TreeMap? a) it preserves order of insertion b) it allows null as key

A. a) No. it doesn't preserve order of insertion. It keeps keys in sorted order.
   b) No. it doesn't allow null as key

## 9. Which exception does the clone() method throw? clone() method is part of the _____ class.

A. CloneNotSupportedException, java.lang.Object

## 10. 

***
## 1. What is meant by stack in java follows LIFO?

A. It means that when a series of methods is executed, the allocation of local variables happens in stack, but deallocation happens in reverse order. i.e. latest executed method will lose its variables first, then its calling function, then its calling function and so on.

## 2. How are objects stored in stack?

A. Only the reference of an object is stored in stack, the values held in instance variables are stored in heap. The reference points to this memory location in heap.

## 3. Where are static members stored? Heap or Stack?

A. neither. they are stored in a separate section called MetaSpace.

## 4. What are the different categories within Heap memory?

A. 1. younger generation which has (a) Eden (b) Survivor 1 (c) Survivor 2

## 5. How does minor garbage collection happen?

A. The minor GC marks objects in heap that have no reference to them. It then moves the others to either Survivor 1 or Survivor 2. Then cleans up Eden.

## 6. Before JDK 1.8, Metaspace was called ________ 

A. Permanent space.

## 7. If permanent space is not part of Heap, where does it store static members?

A. Static members of permanent/meta space are stored directly in the OS/native memory.

## 8. 