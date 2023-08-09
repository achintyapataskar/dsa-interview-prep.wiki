## 1. How many threads can be run in Apache Tomcat by default?

A. 60

## 2. What are some important applications of multithreaded programming?

A. Games, multimedia etc.

## 3. Thread programs are run at program level, but processes are run at _____ level

A. Operating System.

## 4. For our jobs to be executed in different thread, jobs have to be _____ of each other. OR Any ____ jobs can be broken into threads.

A. independent

## 5. Another name for run() method which is overriden in user-defined class is called _____

A. JOB

## 6. Which class determines order of execution of threads? Why does it not give constant output?

A. ThreadScheduler. It is part of JVM, and each JVM provides a different implementation so we can't provide any guarantee of order of execution of threads.

## 7. Why can't we use th.run() directly instead of using th.start()?

A. Because th.start() starts a new thread, on the other hand, th.run() executes the normal overriden run method as if it is a simple java method.

## 8. Which are two important activities performed by start() method in Thread class?

A. 1. Register the Thread with thread scheduler 2. Call run() method.

## 9. Can run method be overloaded? Is that called from start() method?

A. Yes, since run is like any other java method, in the user-class it can be over-ridden. But, start() will always call no-arg method, run(----) must be called explicitly.

## 10. start() method is final, and cannot be overriden. T/F ?

A. False. start() method can be overriden and it will be given priority over default start() method of Thread class.

## 11. This exception is executed when start() method is called once again without stopping the thread.

A. IllegalThreadStateException

## 12. What is Target Runnable in Java?

A. It is the object of Runnable Impl class passed in Thread constructor so that it can make use of start(), and stop() methods in thread, and run() from implemented Runnable class.

## 13. List the 8 ways of thread creation programmatically.

A.    

```java

      i. Thread t = new Thread();

     ii. Thread t = new Thread(Runnable r);

    iii. Thread t = new Thread(String name);

     iv. Thread t = new Thread(Runnable r, String name);

      v. Thread t = new Thread(ThreadGroup tg, String name);

     vi. Thread t = new Thread(ThreadGroup tg, Runnable r);

    vii. Thread t = new Thread(ThreadGroup tg, Runnable r, String name);

   viii. Thread t = new Thread(ThreadGroup tg, Runnable r, String name, long stackSize);

   ```

## 14. Do all threads in java have names, even if not provided by the programmer?

A. Yes, if no name is provided by the programmer, it is provided by the JVM.

## 15. What is the range of priorities that can be assigned to a thread? Which has min priority and which has max priority?

A. 1(minimum) to 10(maximum).

## 16. Which three constants are usually used to assign priority?
A. 
```java
 Thread.MIN_PRIORITY  = 1; 

 Thread.NORM_PRIORITY = 5;

 Thread.MAX_PRIORITY = 10;
```

## 17. Because thread priorities are set on all threads, it is always possible to predict which thread will execute first. T/F?

A. False. if two threads have different priorities, the one with higher priority will execute first, but if priorities are the same, then threads can execute in any order.

## 18. How are default priorities assigned to thread?

A. The default priority of any thread is inherited from parent thread, and default priority of main thread is 5.

## 19. Once priority is set, we can guarantee the execution order of threads. T/F

A. False. Sometimes the underlying OS need not support priorities.

## 20. Which 3 methods are used to pause a thread?

A. yeild(); join(); sleep();

## 21. Explain the use of yeild method.

A. yeild() method is used to pause a thread and then give a chance to another thread of the same OR higher priority.

## 22. What is a native method?

A. A native method is a method which is not written in java, it is written in another language, and relies on system-specific details. This makes code less portable.

## 23. What is the difference between join() and yeild() methods?

A. yeild is called to make the current executing thread step out of memory if any other thread of higher/same priority is present in queue, and join is used to move the current executing thread out of memory till the thread on which join is called is completed execution.

## 23. 