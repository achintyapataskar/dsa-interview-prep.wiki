## 1. Write code to create a stream from java array.

Stream.of(yourArrayVariable);

## 2. What are streams?

Streams are wrappers on collections that support functional-style programming.

## 3. Streams can change underlying data. T/F ?

False. Streams cannot modify underlying data. They only read data from collection.

## 4. What is a terminal operation. Give examples.

A terminal operation is one in which the stream is considered consumed. No further stream operations are allowed after this. These functions return other than stream type of data.
eg. forEach(), collect().