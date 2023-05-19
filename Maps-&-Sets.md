## Is the syntax `Set<type> setName = new Set<type>();` correct to declare a set?

No, since set is actually an interface, it can't be instantiated. It must be created with the constructor of a concrete class.
Such as `HashSet`. `Set<type> setName = new HashSet<type>();`

## Write an implementation of a hashmap in JAVA, and traverse it using an iterator.
```java
Map<String, Integer> stringLengthMap = new HashMap<String, Integer>();
System.out.println("Map Created");
stringLengthMap.put("one", 3);
stringLengthMap.put("two", 3);
stringLengthMap.put("three", 5);
            
Set slmSet = stringLengthMap.entrySet();
Iterator it = slmSet.iterator();
while(it.hasNext()) {
  Map.Entry entry = (Map.Entry)it.next();
  System.out.println(entry.getKey() + " " + entry.getValue());
}
   
```

## This method is used to compare contents of two maps. Name it, with syntax.

`map1.equals(map2)`

***

**Q1.**  Why can't we iterate over maps using iterators?

**Q2.**  This method is used to remove elements from a map. Write an example of it.

**Q3.**  How will you iterate without `Iterator` over a map?

**Q4.**  A hashmap can have only multiple null keys, and multiple null values. True/False?

**Q5.**  HashMap extends ____ class and implements ____ interface.

**A1.** Iterators work only on collections. Maps are not collections.

**A4.** `False` there can be only one null key, and multiple null values.

**A5.** Extends `AbstractMap` and implements `Map` Interface.

***
