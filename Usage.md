This is the documentation for Awaitility 4.x and above. For version 3.x and below please refer to [this](Usage-(Legacy)) documentation instead.

---

For Scala documentation click [here](Scala).<br>
For Groovy documentation click [here](Groovy).<br>
For Kotlin documentation click [here](Kotlin).<br>

---

# Contents
1. [Static imports](#static-imports)
1. [Usage examples](#usage-examples)
   1. [Simple](#simple)
   1. [Reusing Conditions](#reusing-conditions)
   1. [Fields](#fields)
   1. [Atomic, Adders and Accumulators](#atomic-adders-and-accumulators)
   1. [Advanced](#advanced)
   1. [Lambdas](#lambdas)
   1. [Using AssertJ or Fest Assert](#using-assertj-or-fest-assert)
   1. [Ignoring Exceptions](#ignoring-exceptions)
   1. [Checked exceptions in Runnable lambda expressions](#checked-exceptions-in-runnable-lambda-expressions)
   1. [At Least](#at-least)
   1. [Ignoring uncaught exceptions](#ignoring-uncaught-exceptions)
   1. [Assert that a value is maintained (during)](#assert-that-a-value-is-maintained)
1. [Thread Handling](#thread-handling)
1. [Exception handling](#exception-handling)
1. [Deadlock detection](#deadlock-detection)
1. [Defaults](#defaults)
1. [Polling](#polling)
    1. [Fixed](#fixed-poll-interval)
    1. [Fibonacci](#fibonacci-poll-interval)
    1. [Iterative](#iterative-poll-interval)
    1. [Custom](#custom-poll-interval)
1. [Condition Evaluation Listener](#condition-evaluation-listener)
1. [Fail-Fast Conditions](#fail-fast-conditions)
1. [Important](#important)
1. [Links and code examples](#links-and-code-examples)

# Static imports
In order to use Awaitility effectively it's recommended to statically import the following methods from the Awaitility framework:
  * `org.awaitility.Awaitility.*`

It may also be useful to import these methods:

  * `java.time.Duration.*`
  * `java.util.concurrent.TimeUnit.*`
  * `org.hamcrest.Matchers.*`
  * `org.junit.Assert.*`

# Usage examples

## <a name="example-1---simple"></a>Simple
Let's assume that we send a "add user" message to our asynchronous system like this:

```java
publish(new AddUserMessage("Awaitility Rocks"));
```

In your test case Awaitility can help you to easily verify that the database has been updated. In its simplest form it may look something like this:

```java
await().until(newUserIsAdded());
```

`newUserIsAdded` is a method that you implement yourself in your test case. It specifies the condition that must be fulfilled in order for Awaitility to stop waiting.

```java
private Callable<Boolean> newUserIsAdded() {
	return () -> userRepository.size() == 1; // The condition that must be fulfilled
}
```

You can of course also inline the `newUserIsAdded` method and just write:

```java
await().until(() -> userRepository.size() == 1);
```

By default Awaitility will wait for 10 seconds and if the size of the user repository is not equal to 1 during this time it'll throw a [ConditionTimeoutException](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/core/ConditionTimeoutException.html) failing the test. If you want a different timeout you can define it like this:

```java
await().atMost(5, SECONDS).until(newUserWasAdded());
```

## <a name="example-2---better-reuse"></a>Reusing Conditions

Awaitility also supports splitting up the condition into a supplying and a matching part for better reuse. The example above can also be written as:

```java
await().until( userRepositorySize(), equalTo(1) );
```

The `userRepositorySize` method is now a `Callable` of type `Integer`:
```java
private Callable<Integer> userRepositorySize() {
      return () -> userRepository.size(); // The suppling part of the condition
}
```

`equalTo` is a standard <a href="http://code.google.com/p/hamcrest/">Hamcrest</a> matcher specifying the matching part of the condition for Awaitility.

Now we could reuse the `userRepositorySize` in a different test. E.g. let's say we have a test that adds three users at the same time:

```java
publish(new AddUserMessage("User 1"), new AddUserMessage("User 2"), new AddUserMessage("User 3"));
```

We now reuse the `userRepositorySize` "condition supplier" and simply update the Hamcrest matcher:
```java
await().until( userRepositorySize(), equalTo(3) );
```

In simple cases like this you could of course also make use of Java method references:

```java
await().until(userRepository::size, equalTo(3) );
```

## <a name="example-4---fields"></a>Fields
You can also build the suppling part by referring to a field. E.g:

```java
await().until( fieldIn(object).ofType(int.class), equalTo(2) );
```

or:

```java
await().until( fieldIn(object).ofType(int.class).andWithName("fieldName"), equalTo(2) );
```

or:

```java
await().until( fieldIn(object).ofType(int.class).andAnnotatedWith(MyAnnotation.class), equalTo(2) );
```

## <a name="example-5---atomic"></a>Atomic, Adders and Accumulators

If you're using [Atomic](http://download.oracle.com/javase/1,5.0/docs/api/java/util/concurrent/atomic/package-summary.html) structures Awaitility provides a simple way to wait until they match a specific value:

```java
AtomicInteger atomic = new AtomicInteger(0);
// Do some async stuff that eventually updates the atomic integer
await().untilAtomic(atomic, equalTo(1));
```

or if you prefer AssertJ:

```java
AtomicInteger atomic = new AtomicInteger(0);
// Do some async stuff that eventually updates the atomic integer
await().untilAtomic(atomic, value -> assertThat(value).isEqualTo(1));
```

Waiting for an AtomicBoolean is even simpler:

```java
AtomicBoolean atomic = new AtomicBoolean(false);
// Do some async stuff that eventually updates the atomic boolean
await().untilTrue(atomic);
```

If you're using Adders, such as [LongAdder](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/atomic/LongAdder.html), Awaitility allows you to simply wait for it to reach a certain value:

```java
await().untilAdder(myLongAdder, equalTo(5L))
```

or if you prefer AssertJ:

```java
await().untilAdder(myLongAdder, value -> assertThat(value).isEqualTo(5L));
```

Likewise, if using Accumulators such as [LongAccumulator](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/atomic/LongAccumulator.html), you can do:

```java
await().untilAccumulator(myLongAccumulator, equalTo(5L))
``` 
or if you prefer AssertJ:

```java
await().untilAccumulator(myLongAccumulator, value -> assertThat(value).isEqualTo(5L));
```

## <a name="example-6---advanced"></a>Advanced
Use a poll interval of 100 milliseconds with an initial delay of 20 milliseconds until customer status is equal to "REGISTERED". This example also uses a named await by specifying an alias ("customer registration"). This makes it easy to find out which await statement that failed if you have multiple awaits in the same test.
```java
with().pollInterval(ONE_HUNDERED_MILLISECONDS).and().with().pollDelay(20, MILLISECONDS).await("customer registration").until(
            customerStatus(), equalTo(REGISTERED));
```

You can also specify an alias like this:

```java
await().with().alias("my alias"). ..
```

To use a non-fixed poll interval refer to the [poll interval](#polling) documentation.

## <a name="example-7---java-8"></a>Lambdas
You can use lambda expressions in your conditions:

```java
await().atMost(5, SECONDS).until(() -> userRepository.size() == 1);
```

Or method references:

```java
await().atMost(5, SECONDS).until(userRepository::isNotEmpty);
```

Or a combination of method references and Hamcrest matchers:

```java
await().atMost(5, SECONDS).until(userRepository::size, is(1));
```

You can also use a predicate:

```java
await().atMost(5, SECONDS).until(userRepository::size, size -> size == 1);
```

For examples refer to the <a href="http://www.jayway.com/2014/04/23/java-8-and-assertj-support-in-awaitility-1-6-0/">Jayway team blog</a>. 

## <a name="example-8---using-assertj-or-fest-assert"></a>Using AssertJ or Fest Assert

You can use <a href="http://joel-costigliola.github.io/assertj/">AssertJ</a> or <a href="https://code.google.com/p/fest/">Fest Assert</a> as an alternative to Hamcrest (it's actually possible to use any third party library that throws exception on error). 

```java
await().atMost(5, SECONDS).untilAsserted(() -> assertThat(fakeRepository.getValue()).isEqualTo(1));
```

As of Awaility 4.3.0 you can also do:

```java
await().atMost(5, SECONDS).untilAsserted(fakeRepository::getValue, value -> assertThat(value).isEqualTo(1));
```

## <a name="example-9---ignoring-exceptions"></a>Ignoring Exceptions
It's sometimes useful to ignore certain types of exceptions during condition evaluation. For example if you're waiting for something that throws exceptions as an intermediate state before the final state is reached. As an example take Spring's [SocketUtils](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/util/SocketUtils.html) class that allows you to find an TCP port in a given range. It will throw an exception if no port is available in the given range. So let's say we know that some ports in a given range are not available but we want to wait for them to be so. This is an example where we may choose to ignore any exception thrown by `SocketUtils`. For example:

```java
given().ignoreExceptions().await().until(() -> SocketUtils.findAvailableTcpPort(x,y));
```

This instruct Awaitility to ignore all caught exceptions during condition evaluation. Exceptions will be treated as evaluating to false. The test will not fail (unless it times out) upon an exception matching the supplied exception type. You can also ignore specific exceptions:

```java
given().ignoreException(IllegalStateException.class).await().until(() -> SocketUtils.findAvailableTcpPort(x,y));
```

or using a Hamcrest matcher:

```java
given().ignoreExceptionsMatching(instanceOf(RuntimeException.class)).await().until(() -> SocketUtils.findAvailableTcpPort(x,y));
```
or a predicate (Java 8):

```java
given().ignoreExceptionsMatching(e -> e.getMessage().startsWith("Could not find an available")).await().until(something());
```

You can also ignore instances of `Throwable`.

## <a name="example-10---checked-exceptions-in-runnable-lambda-expressions"></a>Checked exceptions in Runnable lambda expressions

A `Runnable` interface in Java doesn't allow you to throw checked exceptions. So if you have a method like this:

```java
public void waitUntilCompleted() throws Exception { ... }
```

that may throw an exception, you are forced you catch the exception if `untilAsserted` took a `Runnable` as its parameter value:

```java
await().untilAsserted(() -> {
   try {
      waitUntilCompleted();
   } catch(Exception e) {
     // Handle exception
   }
});
```

Luckily Awaitility gets around this by introducing a [ThrowingRunnable](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/core/ThrowingRunnable.html) interface that you pass to `untilAsserted` instead of a `Runnable`. So the code you need to write simply looks like this:

```java
await().untilAsserted(() -> waitUntilCompleted());
```

## <a name="example-11---at-least"></a>At Least

You can instruct Awaitility wait *at least* a certain amount of time. For example:

```java
await().atLeast(1, SECONDS).and().atMost(2, SECONDS).until(value(), equalTo(1));
```

In case the condition is fulfilled before the duration specified by `atLeast` an exception is thrown indicating that the condition shouldn't be completed earlier than the specified duration.

### <a name="example-12---ignoring-uncaught-exceptions"></a>Ignoring uncaught exceptions

If you're migrating code from using `Thread.sleep(..)` to Awaitility beware that in some cases the Awaitility test cases might fail due to exceptions being thrown from other threads. This is because the Awaitility catches all uncaught exceptions by default. So if you previously used `Thread.sleep(..)` then chances are that you didn't catch exceptions from other threads. If you're happy with this behavior and don't want Awaitility to catch these exceptions you can disable this functionality by using `dontCatchUncaughtExceptions`:

```java
@Test
public void dontCatchUncaughtExample() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setMaxPoolSize(1);
    executor.afterPropertiesSet();

    executor.execute(new ErrorTestTask());
    ListenableFuture<?> future = executor.submitListenable(new ErrorTestTask());

    Awaitility.await()
              .dontCatchUncaughtExceptions()
              .atMost(1, TimeUnit.SECONDS)
              .pollInterval(10, TimeUnit.MILLISECONDS)
              .until(future::isDone);
}

private static class ErrorTestTask implements Runnable {
    @Override
    public void run() {
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        throw new RuntimeException(Thread.currentThread().getName() + " -> Error");
    }
}
```

### <a name="assert-that-a-value-is-maintained"></a>Assert that a value is maintained

As of Awaitility 4.0.2 it's possible to assert that a value is maintained during a specific period of time. For example if you need to make sure that a value in a repository maintains a specific value during 800 out of 1500  milliseconds:

```java
await().during(800, MILLISECONDS).atMost(1500, MILLISECONDS).until(() -> myRepository.findById("id"), equalTo("something"));
```

Awaitility will wait for at most 1500 milliseconds and while doing so `myRepository.findById("id")` must be equal to "something" for at least 800 milliseconds.

# Thread Handling

Awaitility allows for fine-grained thread configuration. This is done by suppling a Thread (supplier) or `ExecutorService` that will be used when Awaility polls the condition. Note that this is an advanced feature and should be used sparingly. For example:

```java
given().pollThread(Thread::new).await().atMost(1000, MILLISECONDS).until(..);
```

another way is to specify an `ExecutorService`:

```java
ExecutorSerivce es = ...
given().pollExecutorService(es).await().atMost(1000, MILLISECONDS).until(..);
```

This is useful for example if you need to wait for conditions that poll a [ThreadLocal](https://docs.oracle.com/javase/7/docs/api/java/lang/ThreadLocal.html) variable. 

In some situations it's important to be able to instruct Awaitility to use the same thread as the test case that starts Awaitility. For this reason Awaitility 3.0.0 introduced the [pollInSameThread](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/core/ConditionFactory.html#pollInSameThread--) method:

```java
with().pollInSameThread().await().atMost(1000, MILLISECONDS).until(...);
```

This is an advanced feature and you should be careful when combining "pollInSameThread" with conditions that wait forever (or a long time) since Awaitility cannot interrupt the thread when it's using the same thread as the test.


# Exception handling
By default Awaitility catches uncaught throwables in all threads and propagates them to the awaiting thread. This means that your test-case will indicate failure even if it's not the test-thread that threw the uncaught exception.

You can choose to ignore certain exceptions or throwables, see [here](#example-9---ignoring-exceptions).

If you don't need to catch exceptions in all threads you can use [dontCatchUncaughtExceptions](#example-12---ignoring-uncaught-exceptions).

# Deadlock detection
Awaitility automatically detects deadlocks and associates the cause of the [ConditionTimeoutException](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/core/ConditionTimeoutException.html) with a [DeadlockException]( http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/core/DeadlockException.html). The `DeadlockException` contains information on what threads are causing the deadlock.

# Defaults
If you don't specify any timeout Awaitility will wait for 10 seconds and then throw a [ConditionTimeoutException](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/core/ConditionTimeoutException.html) if the condition has not been fulfilled. By default the poll interval and poll delay are 100 milliseconds. You can also specify the default values yourself using:
  
```java
  Awaitility.setDefaultTimeout(..)
  Awaitility.setDefaultPollInterval(..)
  Awaitility.setDefaultPollDelay(..)
```

You can also configure these defaults using JVM system properties when Awaitility is initialized. The values use ISO-8601 duration format:

```text
-Dawaitility.defaultTimeout=PT5S
-Dawaitility.defaultPollInterval=PT0.1S
-Dawaitility.defaultPollDelay=PT0.2S
```

If a system property cannot be parsed Awaitility falls back to the normal built-in default value. Also note that `Awaitility.reset()` resets the defaults back to the property-derived values when such properties are defined.
  
You can also reset back to the default values using `Awaitility.reset()`.

# Polling 

Note that since Awaitility uses polling to verify that a condition matches it's not recommended to use it for precise performance testing. In these cases it's better to use an AOP framework such as AspectJ's compile-time weaving.

Also note that [Duration.ZERO](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/Duration.html#ZERO) is used as start value for all non-fixed poll intervals. For fixed poll intervals the poll delay is equal to the duration of the `FixedPollInterval` for backward compatibility reasons.

Have a look at [this blog](http://code.haleby.se/2015/11/27/non-fixed-poll-intervals-in-awaitility/) for additional details.

## Fixed Poll Interval
This is the default poll interval mechanism of Awaitilty. When using the DSL in the normal way such as:

```java
with().pollDelay(100, MILLISECONDS).and().pollInterval(200, MILLISECONDS).await().until(<condition>);
```

Awaitility will use a [FixedPollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/pollinterval/FixedPollInterval.html). This means that Awaitility will check if the specified condition is fulfilled for the first time after a "poll delay" (the initial delay before the polling begins, 100ms in the example above). Unless explicitly specified, Awaitility will use the same poll delay as poll interval (note that this is only true of fixed poll intervals like in the example above). This means that it checks the condition periodically first after the given poll delay, and subsequently with the given poll interval; that is conditions are checked after pollDelay then pollDelay+pollInterval, then pollDelay + (2 * pollInterval), and so on. If you change the poll interval the poll delay will also change to match the specified poll interval _unless_ you've specified a poll delay explicitly.

## Fibonacci Poll Interval

The [FibonacciPollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/pollinterval/FibonacciPollInterval.html) generates a non-linear poll interval based on the fibonacci sequence. Usage example:

```java
with().pollInterval(fibonacci()).await().until(..);
```

where `fibonacci` is statically imported from `org.awaitility.pollinterval.FibonacciPollInterval`. This will generate a poll interval of `1, 1, 2, 3, 5, 8, 13, ..` milliseconds. You can configure the time unit to use, for example seconds instead of milliseconds:

```java
with().pollInterval(fibonacci(TimeUnit.SECONDS)).await().until(..);
```

Or a bit more english-like:

```java
with().pollInterval(fibonacci().with().timeUnit(SECONDS).and().offset(5)).await().until(..);
```

Offset means that the fibonacci sequence is started from this offset (by default the offset is 0). The offset can also be negative (-1) to start with 0 (`fib(0)` = 0).

## Iterative Poll Interval

 A poll interval that is generated by a function and a start duration. The function is free to do anything with the duration.
For example:

```java
await().with().pollInterval(iterative(duration -> duration.multiply(2)), Duration.FIVE_HUNDRED_MILLISECONDS).until(..);
```

or a bit more english-like:

```java
await().with().pollInterval(iterative(duration -> duration.multiply(2)).with().startDuration(FIVE_HUNDRED_MILLISECONDS)).until(..);
```

This generates a poll interval sequence that looks like this (ms): `500, 1000, 2000, 4000, 8000, 16000, ...`

Note that if you specify a poll delay this delay will take place <i>before</i> the first poll interval is generated by this poll interval. See [javadoc](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/pollinterval/IterativePollInterval.html) for more info. 

## Custom Poll Interval

It's possible to roll your own poll interval by implementing the [PollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/pollinterval/PollInterval.html) interface. This is a functional interface so in Java 8 you can just do like this:

```java
await().with().pollInterval((__, previous) -> previous.multiply(2).plus(1)).until(..);
```

In this example we create a `PollInterval` that is implemented as a (bi-) function that takes the previous poll interval duration and multiplies it by 2 and adds 1. `__` just signals that we don't care about the poll count that is also provided by the [PollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/pollinterval/PollInterval.html) interface. Poll count is required when creating poll intervals that are not (only) interested in the previous duration but rather generates its duration based on the number of times it has been called. For example the [FibonacciPollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/pollinterval/FibonacciPollInterval.html) uses only the poll count:

```java
await().with().pollInterval((pollCount, __) -> new Duration(fib(pollCount), MILLISECONDS)).until(..);
```

I most cases it shouldn't be necessary to implement a poll interval from scratch. Supply a function to the [IterativePollInterval](#iterative-poll-interval) instead. 

# Condition Evaluation Listener
Awaitility 1.6.1 introduced the concept of <a href="http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/core/ConditionEvaluationListener.html">Condition Evaluation Listener</a>. This can be used to get information each time a condition has been evaluated by Awaitility. You can for example use this to get the intermediate values of a condition before it is fulfilled. It can also be used for logging purposes. For example:
```java
with().
         conditionEvaluationListener(condition -> System.out.printf("%s (elapsed time %dms, remaining time %dms)\n", condition.getDescription(), condition.getElapsedTimeInMS(), condition.getRemainingTimeInMS())).
         await().atMost(Duration.TEN_SECONDS).until(new CountDown(5), is(equalTo(0)));
```
will print the following to the console:
```java
    org.awaitility.AwaitilityJava8Test$CountDown expected (<0> or a value less than <0>) but was <5> (elapsed time 101ms, remaining time 1899ms)
    org.awaitility.AwaitilityJava8Test$CountDown expected (<0> or a value less than <0>) but was <4> (elapsed time 204ms, remaining time 1796ms)
    org.awaitility.AwaitilityJava8Test$CountDown expected (<0> or a value less than <0>) but was <3> (elapsed time 306ms, remaining time 1694ms)
    org.awaitility.AwaitilityJava8Test$CountDown expected (<0> or a value less than <0>) but was <2> (elapsed time 407ms, remaining time 1593ms)
    org.awaitility.AwaitilityJava8Test$CountDown expected (<0> or a value less than <0>) but was <1> (elapsed time 508ms, remaining time 1492ms)
    org.awaitility.AwaitilityJava8Test$CountDown reached its end value of (<0> or a value less than <0>) (elapsed time 610ms, remaining time 1390ms)
```

There's a built-in `ConditionEvaluationListener` for logging called <a href="http://static.javadoc.io/org.awaitility/awaitility/4.3.0/org/awaitility/core/ConditionEvaluationLogger.html">ConditionEvaluationLogger</a> that you can use like this:

```java
with().conditionEvaluationListener(new ConditionEvaluationLogger()).await(). ...
```

Awaitility 4.0.2 introduces three new hooks (default methods) in the `ConditionEvaluationListener` interface:

| Method        | Description   | 
| ------------------ |-------------|
| beforeEvaluation   | Hook that is called before a condition is evaluated |
| exceptionIgnored   | Handle ignored exception that get thrown while condition evaluation |
| onTimeout          | Hook that is called when a condition has timed out      |


As of Awaitility 4.1.0 `ConditionEvaluationLogger` takes a `Consumer<String>` with a pre-assembled logging message. You can use this to for example log intermediary values using slf4j instead of `System.out.println` or log to to disk or a data structure such as `CopyOnWriteArrayList`. For example:

```java
await().conditionEvaluationListener(new ConditionEvaluationLogger(log::info)).until(<some condition>);
```

This will log using the logger `log` instead of printing to the console.

# Fail-Fast Conditions

Awaitility (as of version 4.1.0) supports something called "fail-fast conditions". This is a special condition that, if fulfilled, will throw a `org.awaitility.core.TerminalFailureException` immediately, thus failing the test. This is good when you have a condition that you know beforehand should never be evaluated to `true`. So instead of waiting the full duration of a normal condition evaluation period, the test will fail-fast if this condition evaluates to `true`. For example:

```java
await().timeout(Duration.ofSeconds(5))
       .failFast(() -> orders.findById(1234).state == PAID)
       .until(() -> orders.findById(1234).state == VOIDED);
```

This will fail-fast if the state of order 1234 is ever equal to "PAID" during the 5-second evaluation of the condition specified in "until".

If you want a more descriptive error message you can supply a "fail-fast reason":

```java
.. .failFast("Order should never be considered paid when it's voided", () -> orders.findById(1234).state == PAID)
```

As of 4.2.0, you can also use assertions for fail-fast conditions:

```java
await().timeout(Duration.ofSeconds(5))
       .failFast("Order should never be considered paid when it's voided", 
                 () -> assertThat(orders.findById(1234).state).isEqualTo(PAID))
       .until(() -> orders.findById(1234).state == VOIDED);
```

This will include both the message ("Order should never be considered paid when it's voided") and the `AssertionError` provided by assertj (or your assertion library of choice) for better error details.


It's also possible to configure a fail-fast reason globally for all tests:

```java
Awaitility.setDefaultFailFastCondition(something::thatReturnsTrueOrFalse);
Awaitility.setDefaultFailFastCondition(() -> assertThat(something).isEqualTo("error"));
```

# Important
Awaitility does nothing to ensure thread safety or thread synchronization! This is your responsibility! Make sure your code is correctly synchronized or that you are using thread-safe data structures such as volatile fields or classes such as AtomicInteger and ConcurrentHashMap. 
 

# Links and code examples
  1. [Awaitility test case](https://github.com/awaitility/awaitility/blob/master/awaitility/src/test/java/org/awaitility/AwaitilityTest.java)
  1. [Awaitility test case Java 8](https://github.com/awaitility/awaitility/blob/master/awaitility-java8-test/src/test/java/org/awaitility/AwaitilityJava8Test.java)
  2. [Field supplier test case](https://github.com/awaitility/awaitility/blob/master/awaitility/src/test/java/org/awaitility/UsingFieldSupplierTest.java)
  3. [Atomic test case](https://github.com/awaitility/awaitility/blob/master/awaitility/src/test/java/org/awaitility/UsingAtomicTest.java)
  4. [Presentation](http://awaitility.googlecode.com/files/awaitility-khelg-2011.pdf) from [Jayway](http://www.jayway.com)'s KHelg 2011
