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
      1. [Timeout message](#timeout-message)
   1. [Lambdas](#lambdas)
   1. [Using AssertJ or Fest Assert](#using-assertj-or-fest-assert)
   1. [Ignoring Exceptions](#ignoring-exceptions)
   1. [Checked exceptions in Runnable lambda expressions](#checked-exceptions-in-runnable-lambda-expressions)
   1. [At Least](#at-least)
   1. [Ignoring uncaught exceptions](#ignoring-uncaught-exceptions)
   1. [Assert that a value is maintained (during)](#assert-that-a-value-is-maintained)
   1. [Wait until an exception is thrown](#wait-until-an-exception-is-thrown)
   1. [Awaiting without throwing on timeout](#awaiting-without-throwing-on-timeout)
1. [Thread Handling](#thread-handling)
1. [Exception handling](#exception-handling)
1. [Deadlock detection](#deadlock-detection)
1. [Defaults](#defaults)
1. [Durations](#durations)
1. [Polling](#polling)
    1. [Fixed](#fixed-poll-interval)
    1. [Fibonacci](#fibonacci-poll-interval)
    1. [Exponential backoff](#exponential-backoff-poll-interval)
    1. [Iterative](#iterative-poll-interval)
    1. [Custom](#custom-poll-interval)
1. [Condition Evaluation Listener](#condition-evaluation-listener)
1. [Run code when an await times out](#run-code-when-an-await-times-out)
1. [Fail-Fast Conditions](#fail-fast-conditions)
1. [Android](#android)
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

By default Awaitility will wait for 10 seconds and if the size of the user repository is not equal to 1 during this time it'll throw a [ConditionTimeoutException](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/ConditionTimeoutException.html) failing the test. If you want a different timeout you can define it like this:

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
with().pollInterval(ONE_HUNDRED_MILLISECONDS).and().with().pollDelay(20, MILLISECONDS).await("customer registration").until(
            customerStatus(), equalTo(REGISTERED));
```

You can also specify an alias like this:

```java
await().with().alias("my alias"). ..
```

To use a non-fixed poll interval refer to the [poll interval](#polling) documentation.

### Timeout message

An alias tells you which await failed. Sometimes you also want to know what the system looked like when it failed. Use `timeoutMessage` for that (since 4.4.0):

```java
await().atMost(5, SECONDS)
       .timeoutMessage(() -> "Order " + orderId + " was in state " + orders.stateOf(orderId))
       .until(() -> orders.stateOf(orderId) == SHIPPED);
```

If the condition is not fulfilled in time, your text is added on a new line after the normal timeout message:

```
org.awaitility.core.ConditionTimeoutException: Condition with lambda expression in com.example.OrderTest was not fulfilled within 5 seconds.
Order 42 was in state PENDING
```

Some things to know:

* The supplier is only called when the await times out (or an `atLeast` constraint is violated), and then only once. So it sees the state at the moment of failure, and it costs nothing when the await succeeds.
* The text is added to the normal message. It does not replace it. The alias and the "expected X but was Y" part are kept.
* It works with `until`, `untilAsserted`, `untilAtomic`, `untilAdder` and the other `until` methods, and with an alias.
* The same text is added when an `atLeast` constraint is violated, and a `ConditionEvaluationListener` gets the full message in `onTimeout`.
* Fail-fast failures and exceptions thrown by the condition keep their own messages. The text is only added to timeouts.
* If the supplier returns `null` or an empty string, nothing is added.
* If the supplier throws an exception, you still get the `ConditionTimeoutException` with the normal message. The exception from the supplier is added to it as a suppressed exception.
* Calling `timeoutMessage(null)` removes a supplier you set earlier in the same statement.

For a fixed name, use an alias instead. The Kotlin DSL has this as `withTimeoutMessage`, see [Kotlin](Kotlin).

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

As of Awaitility 4.3.0 you can also do:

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

Luckily Awaitility gets around this by introducing a [ThrowingRunnable](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/ThrowingRunnable.html) interface that you pass to `untilAsserted` instead of a `Runnable`. So the code you need to write simply looks like this:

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

As of Awaitility 4.0.2 you can assert that a value is maintained for a period of time. For example, to make sure that a value in a repository keeps a specific value continuously for at least 800 milliseconds, within at most 1500 milliseconds:

```java
await().during(800, MILLISECONDS).atMost(1500, MILLISECONDS).until(() -> myRepository.findById("id"), equalTo("something"));
```

Awaitility waits for at most 1500 milliseconds. During that time `myRepository.findById("id")` must be equal to "something" for an unbroken period of at least 800 milliseconds. If the value changes in between, the period starts over. (The condition is checked at each poll, so "unbroken" means at every poll in that period.)

#### How `during` and the timeout work together

The `during` period starts at the first evaluation that succeeds. That evaluation never happens before the poll delay (100 milliseconds by default). The timeout, on the other hand, counts from the start of the await. So the timeout must leave room for the poll delay plus the `during` period.

As of Awaitility 4.4.0:

* If you don't set a timeout yourself, Awaitility adds the `during` period to the default timeout. With the default timeout of 10 seconds, `during(10, SECONDS)` gets 20 seconds in total, so this works:

  ```java
  await().during(10, SECONDS).until(() -> myRepository.findById("id"), equalTo("something"));
  ```

  This also applies to a default timeout set with `Awaitility.setDefaultTimeout(..)` or the `awaitility.defaultTimeout` system property. A default timeout of forever stays forever.

* If you set a timeout yourself (`atMost`, `timeout`, `between` or `waitAtMost`), Awaitility uses it as is. If the timeout minus the poll delay is not larger than the `during` period, the condition can never be fulfilled. Awaitility then fails at once with a `ConditionTimeoutException` that says so, instead of polling until the timeout. For example:

  ```java
  // Fails at once: the condition would need to hold for 5 seconds, but only 900 ms are left after the poll delay
  await().atMost(1, SECONDS).pollDelay(100, MILLISECONDS).during(5, SECONDS).until(..);
  ```

  The message tells you what to change:

  ```
  Condition can never be fulfilled: during(5 seconds) needs the condition to hold for longer than atMost(1 second) minus pollDelay(100 milliseconds) allows. Use an atMost larger than 5 seconds 100 milliseconds, or leave atMost unset so that the default timeout is extended by the during period.
  ```

  This failure goes through the normal timeout path, so a `ConditionEvaluationListener`, `onTimeout(..)` and `untilOrTimeout(..)` see it like any other timeout.

  Pick a timeout comfortably larger than the poll delay plus the `during` period. It also needs room for at least one poll interval after the `during` period has passed, since that is when Awaitility can see that the condition held long enough.

If the last poll before the timeout found the condition fulfilled, but it had not held for the whole `during` period yet, the error message says so, for example "Condition was fulfilled but did not remain fulfilled for 800 milliseconds within 1 second 500 milliseconds." In other cases you get the usual "was not fulfilled" message.

#### Make sure something does not happen

`during` together with a [fail-fast condition](#fail-fast-conditions) lets you check that something does *not* happen for a while, and fail at once if it does. For example, after shutting down a scheduler, check that a counter stays at 14 for 70 seconds:

```java
await().during(70, SECONDS)
       .failFast("Counter changed after shutdown", () -> counter.get() != 14)
       .until(() -> counter.get() == 14);
```

Since no timeout is set, the default timeout is extended by the `during` period, so this passes after about 70 seconds if the counter never changes. If it changes, the fail-fast condition throws a `TerminalFailureException` at the next poll.

## Wait until an exception is thrown

Sometimes the thing you wait for is a failure. A server that you shut down should start refusing connections. A cache entry should expire and make a lookup throw. Use `untilThrown` for this (since 4.4.0):

```java
IOException e = await().atMost(5, SECONDS).untilThrown(() -> client.fetch("/status"), IOException.class);
assertThat(e).hasMessageContaining("Connection refused");
```

Awaitility polls the code until it throws an `IOException` and then returns that exception, so you can make more assertions on it.

What happens on each poll:

* The code throws the expected exception, or a subclass of it. The wait is over and the exception is returned.
* The code returns normally. Awaitility polls again.
* The code throws some other exception. The wait fails right away with that exception, just like it does for `until(..)`. If you expect other exceptions while you wait, ignore them, for example with `ignoreException(IllegalStateException.class)` or `ignoreExceptions()`. Then Awaitility keeps polling.

The expected exception always ends the wait, even if you also ignore it with `ignoreExceptions()`.

The code can return a value (a `Callable`) or nothing (a `ThrowingRunnable`):

```java
IllegalStateException e = await().untilThrown(() -> connection.send(message), IllegalStateException.class);
```

`untilThrown` also accepts subclasses. If you wait for an `IOException`, a `FileNotFoundException` ends the wait too. Use `untilThrownExactly` if only the exact class should count:

```java
IOException e = await().untilThrownExactly(() -> client.fetch("/status"), IOException.class);
```

With `untilThrownExactly`, a subclass is treated like any other exception. It fails the wait unless you ignore it.

If the expected exception is not thrown in time you get a `ConditionTimeoutException`. The message says what was expected and what happened on the last poll, for example:

```
Condition with lambda expression in com.example.MyTest was expected to throw java.io.IOException but it returned 200 within 5 seconds.
```

If the last poll threw an ignored exception, the message says so, and that exception is the cause of the `ConditionTimeoutException`.

One thing to watch out for: a method reference to an overloaded method, like `queue::remove`, gives an "ambiguous" compile error, because it could be either a `Callable` or a `ThrowingRunnable`. Write a lambda instead:

```java
NoSuchElementException e = await().untilThrown(() -> queue.remove(), NoSuchElementException.class);
```

The Kotlin DSL has `untilThrown<T>` and `untilThrownExactly<T>`, see [Kotlin](Kotlin).

## Awaiting without throwing on timeout

Sometimes a timeout is not a test failure. You may want to log what you saw, retry something, or make a softer assertion. Before 4.4.0 you had to catch `ConditionTimeoutException` yourself. Now you can use `untilOrTimeout` instead of `until`. It waits in exactly the same way, but it returns an [AwaitResult](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/AwaitResult.html) instead of throwing when time runs out. It only changes what happens at the timeout. Exceptions thrown by your condition still end the await like with `until`, unless you ignore them with `ignoreExceptions()`:

```java
AwaitResult<Integer> result = await().atMost(Duration.ofSeconds(2))
                                     .untilOrTimeout(repository::count, is(greaterThan(2)));

if (result.isSuccess()) {
    int count = result.getValue();       // the value that matched
} else {
    Integer lastSeen = result.getValue(); // the last value Awaitility saw, it did NOT match
    log.warn(result.getCause().getMessage());
}
```

`AwaitResult` (in `org.awaitility.core`) has these methods:

* `isSuccess()` is `true` if the condition was fulfilled in time.
* `getValue()` is the matched value on success. On failure it is the last value that Awaitility observed, which did not match. It is `null` if the supplier never returned a value.
* `getCause()` is the `ConditionTimeoutException` that `until` would have thrown, with the same message. It is `null` on success.
* `orElseThrow()` returns the value on success and throws the `ConditionTimeoutException` on failure, so you can inspect a result first and still fail the test the normal way.

All the core forms are available:

```java
AwaitResult<Integer> r1 = await().untilOrTimeout(repository::count, is(2));                         // Hamcrest matcher
AwaitResult<Integer> r2 = await().untilOrTimeout(repository::count, count -> count == 2);           // Predicate
AwaitResult<Boolean> r3 = await().untilOrTimeout(() -> repository.count() == 2);                    // Callable<Boolean>, value is the last Boolean
AwaitResult<Void>    r4 = await().untilAssertedOrTimeout(() -> assertThat(repository.count()).isEqualTo(2)); // value is always null
```

Only the timeout becomes a failed result. A violated `atLeast` constraint counts as a timeout too, so it is also a failed result (then `getValue()` is the value that matched too early). Everything else is thrown just like with `until`:

* a `TerminalFailureException` from `failFast(..)`,
* an exception thrown by the condition that you have not told Awaitility to ignore,
* an uncaught exception from another thread (when Awaitility catches uncaught exceptions),
* an `IllegalArgumentException` for invalid settings, such as a poll delay longer than the timeout,
* a `ConditionTimeoutException` from another await nested inside your condition.

A `ConditionEvaluationListener` and an `onTimeout(..)` callback are notified in the same way as for `until`, so they are still called once on timeout.

The Kotlin DSL has `untilOrTimeout` and `untilAssertedOrTimeout`, see [Kotlin](Kotlin).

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

In some situations it's important to be able to instruct Awaitility to use the same thread as the test case that starts Awaitility. For this reason Awaitility 3.0.0 introduced the [pollInSameThread](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/ConditionFactory.html#pollInSameThread--) method:

```java
with().pollInSameThread().await().atMost(1000, MILLISECONDS).until(...);
```

This is an advanced feature and you should be careful when combining "pollInSameThread" with conditions that wait forever (or a long time) since Awaitility cannot interrupt the thread when it's using the same thread as the test.


# Exception handling
By default Awaitility catches uncaught throwables in all threads and propagates them to the awaiting thread. This means that your test-case will indicate failure even if it's not the test-thread that threw the uncaught exception.

You can choose to ignore certain exceptions or throwables, see [here](#example-9---ignoring-exceptions).

If you don't need to catch exceptions in all threads you can use [dontCatchUncaughtExceptions](#example-12---ignoring-uncaught-exceptions).

## How uncaught exceptions are caught, and parallel tests

To catch exceptions from other threads, Awaitility replaces the JVM-wide default uncaught exception handler (`Thread.setDefaultUncaughtExceptionHandler`) while an await is running, and puts the original handler back when the await is done. This has two effects you should know about:

* **Any thread counts.** While an await runs, an uncaught exception from *any* thread in the JVM ends up in that await, also from threads that have nothing to do with your condition. Exceptions you ignore with `ignoreException(..)` and similar are still ignored. Other exceptions fail the await. If your test starts threads that are expected to fail, use `dontCatchUncaughtExceptions()` for that await.
* **Awaits running at the same time share one global handler.** If tests run in parallel in the same JVM (for example JUnit 5 parallel execution), several awaits replace and restore the same handler. An exception from one test's thread can then show up in another test's await, and the original handler may not be restored correctly.

If you run tests in parallel, turn this off for all awaits with `Awaitility.doNotCatchUncaughtExceptionsByDefault()` (for example in a setup method that runs before all tests), and catch failures from your own threads yourself, for example through the `Future` you get when you submit work to an executor. When no await catches uncaught exceptions, the global handler stays as it is. Turning it off for only some awaits is not enough when others still catch, since they all share the same global handler. Exceptions thrown by the condition itself are always reported, in either mode.

# Deadlock detection
Awaitility automatically detects deadlocks and associates the cause of the [ConditionTimeoutException](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/ConditionTimeoutException.html) with a [DeadlockException]( http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/DeadlockException.html). The `DeadlockException` contains information on what threads are causing the deadlock.

## Awaiting in a static initializer

There is one kind of deadlock that Awaitility cannot detect: an await inside a class initializer whose condition needs that same class. This happens with a `static { }` block in Java, or an `init` block in a Kotlin `object` or companion object, for example:

```java
class TestServer {
    static {
        startServer();
        await().atMost(10, SECONDS).until(() -> isServerUp());
    }
}
```

While the initializer runs, the JVM holds the initialization lock of `TestServer`. Awaitility evaluates the condition in another thread. The lambda belongs to `TestServer`, so that thread waits until `TestServer` is initialized, which never happens, because the initializer waits for the condition. The JVM doesn't report this as a deadlock, so the await just times out with a `ConditionTimeoutException` (caused by a `TimeoutException`), and you usually see an `ExceptionInInitializerError`.

The best fix is to move the await out of the initializer. If you can't, use `pollInSameThread()` for that await. Then the condition runs in the initializing thread, which already holds the lock.

# Defaults
If you don't specify any timeout Awaitility will wait for 10 seconds and then throw a [ConditionTimeoutException](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/ConditionTimeoutException.html) if the condition has not been fulfilled. By default the poll interval and poll delay are 100 milliseconds. You can also specify the default values yourself using:
  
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

## Reading the default values

Since 4.4.0 you can ask Awaitility what its current defaults are. The getters reflect the built-in values, the `awaitility.default*` system properties, and anything you changed with `setDefault*` or `reset()`.

```java
Duration timeout = Awaitility.getDefaultTimeout();             // PT10S unless changed
PollInterval interval = Awaitility.getDefaultPollInterval();   // fixed 100 ms unless changed
Duration delay = Awaitility.getDefaultPollDelay();             // null unless set
```

* `getDefaultTimeout()` returns the maximum wait time.
* `getDefaultPollInterval()` returns the `PollInterval` itself, so it can be a fixed, Fibonacci or any custom interval. If you set a Fibonacci interval, you get the same instance back.
* `getDefaultPollDelay()` returns `null` when no default poll delay has been set. In that case each await derives its delay from the poll interval.

`setDefaultPollDelay(..)` accepts `null` since 4.4.0, meaning "no default poll delay". So you can save the defaults, change them for a block of code, and put them back:

```java
Duration savedTimeout = Awaitility.getDefaultTimeout();
PollInterval savedInterval = Awaitility.getDefaultPollInterval();
Duration savedDelay = Awaitility.getDefaultPollDelay();   // may be null
try {
    Awaitility.setDefaultTimeout(Duration.ofMinutes(1));
    // slow tests
} finally {
    Awaitility.setDefaultTimeout(savedTimeout);
    Awaitility.setDefaultPollInterval(savedInterval);
    Awaitility.setDefaultPollDelay(savedDelay);
}
```

The getters are also handy when a test needs to wait a bit longer than the configured default, for example `atMost(Awaitility.getDefaultTimeout().multipliedBy(2))`.

# Durations

Awaitility uses `java.time.Duration` everywhere. The [Durations](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/Durations.html) class contains some predefined values that you can import statically from `org.awaitility.Durations`:

`ONE_MILLISECOND`, `ONE_HUNDRED_MILLISECONDS`, `TWO_HUNDRED_MILLISECONDS`, `FIVE_HUNDRED_MILLISECONDS`, `ONE_SECOND`, `TWO_SECONDS`, `FIVE_SECONDS`, `TEN_SECONDS`, `ONE_MINUTE`, `TWO_MINUTES`, `FIVE_MINUTES`, `TEN_MINUTES` and `FOREVER`.

For example:

```java
await().atMost(FIVE_SECONDS).pollInterval(ONE_HUNDRED_MILLISECONDS).until(..);
```

These are plain `java.time.Duration` instances, so for anything else use the `java.time.Duration` methods directly:

```java
Duration duration = Duration.ofSeconds(5).plusMillis(17); // 5017 milliseconds
```

Durations are immutable, so `plus..`, `minus..` and `multipliedBy(..)` return a new instance. This is mostly useful when you write your own [poll interval](#polling).

Before Awaitility 4.0 there was a class called `org.awaitility.Duration`. It's gone. If you're upgrading old code, use `java.time.Duration` and the constants in `org.awaitility.Durations` instead (see the [4.0.0 release notes](ReleaseNotes40)).

# Polling 

Note that since Awaitility uses polling to verify that a condition matches it's not recommended to use it for precise performance testing. In these cases it's better to use an AOP framework such as AspectJ's compile-time weaving.

Also note that [Duration.ZERO](https://docs.oracle.com/javase/8/docs/api/java/time/Duration.html#ZERO) is used as start value for all non-fixed poll intervals. For fixed poll intervals the poll delay is equal to the duration of the `FixedPollInterval` for backward compatibility reasons.

Have a look at [this blog](http://code.haleby.se/2015/11/27/non-fixed-poll-intervals-in-awaitility/) for additional details.

## Fixed Poll Interval
This is the default poll interval mechanism of Awaitilty. When using the DSL in the normal way such as:

```java
with().pollDelay(100, MILLISECONDS).and().pollInterval(200, MILLISECONDS).await().until(<condition>);
```

Awaitility will use a [FixedPollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/pollinterval/FixedPollInterval.html). This means that Awaitility will check if the specified condition is fulfilled for the first time after a "poll delay" (the initial delay before the polling begins, 100ms in the example above). Unless explicitly specified, Awaitility will use the same poll delay as poll interval (note that this is only true of fixed poll intervals like in the example above). This means that it checks the condition periodically first after the given poll delay, and subsequently with the given poll interval; that is conditions are checked after pollDelay then pollDelay+pollInterval, then pollDelay + (2 * pollInterval), and so on. If you change the poll interval the poll delay will also change to match the specified poll interval _unless_ you've specified a poll delay explicitly.

## Fibonacci Poll Interval

The [FibonacciPollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/pollinterval/FibonacciPollInterval.html) generates a non-linear poll interval based on the fibonacci sequence. Usage example:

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

## Exponential Backoff Poll Interval

The [ExponentialBackoffPollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/pollinterval/ExponentialBackoffPollInterval.html) (since 4.4.0) starts at a given duration and doubles the poll interval after each poll until it reaches a maximum. Usage example:

```java
await().pollInterval(exponential(Duration.ofMillis(500), Duration.ofSeconds(5))).until(..);
```

where `exponential` is statically imported from `org.awaitility.pollinterval.ExponentialBackoffPollInterval`. This will generate poll intervals of 500ms, 1s, 2s, 4s, 5s, 5s, and so on. The interval never grows beyond the maximum.

Both durations must be positive and finite, and the maximum must be at least as large as the start duration. Otherwise an `IllegalArgumentException` is thrown. If the start and the maximum are equal, the interval stays constant.

As with other poll intervals, an explicitly configured poll delay happens first and does not change the start duration. Without an explicit poll delay, the poll delay is the same as the poll interval, so the first check happens after the start duration.

If you want doubling with no upper bound, use the [iterative poll interval](#iterative-poll-interval) instead:

```java
await().pollInterval(iterative(d -> d.multipliedBy(2), Duration.ofMillis(500))).until(..);
```

Note that the iterative interval applies the function to the start duration, so the first interval there is 1s, not 500ms.

## Iterative Poll Interval

 A poll interval that is generated by a function and a start duration. The function is free to do anything with the duration.
For example:

```java
await().with().pollInterval(iterative(duration -> duration.multipliedBy(2), FIVE_HUNDRED_MILLISECONDS)).until(..);
```

or a bit more english-like:

```java
await().with().pollInterval(iterative(duration -> duration.multipliedBy(2)).with().startDuration(FIVE_HUNDRED_MILLISECONDS)).until(..);
```

The function is applied to the start duration as well, so this generates a poll interval sequence that looks like this (ms): `1000, 2000, 4000, 8000, 16000, ...`

Note that if you specify a poll delay this delay will take place <i>before</i> the first poll interval is generated by this poll interval. See [javadoc](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/pollinterval/IterativePollInterval.html) for more info. 

## Custom Poll Interval

It's possible to roll your own poll interval by implementing the [PollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/pollinterval/PollInterval.html) interface. This is a functional interface so in Java 8 you can just do like this:

```java
await().with().pollInterval((__, previous) -> previous.multipliedBy(2).plusMillis(1)).until(..);
```

In this example we create a `PollInterval` that is implemented as a (bi-) function that takes the previous poll interval duration and multiplies it by 2 and adds 1 millisecond. `__` just signals that we don't care about the poll count that is also provided by the [PollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/pollinterval/PollInterval.html) interface. Poll count is required when creating poll intervals that are not (only) interested in the previous duration but rather generates its duration based on the number of times it has been called. For example the [FibonacciPollInterval](http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/pollinterval/FibonacciPollInterval.html) uses only the poll count:

```java
await().with().pollInterval((pollCount, __) -> Duration.ofMillis(fib(pollCount))).until(..);
```

I most cases it shouldn't be necessary to implement a poll interval from scratch. Supply a function to the [IterativePollInterval](#iterative-poll-interval) instead. 

# Condition Evaluation Listener
Awaitility 1.6.1 introduced the concept of <a href="http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/ConditionEvaluationListener.html">Condition Evaluation Listener</a>. This can be used to get information each time a condition has been evaluated by Awaitility. You can for example use this to get the intermediate values of a condition before it is fulfilled. It can also be used for logging purposes. For example:
```java
with().
         conditionEvaluationListener(condition -> System.out.printf("%s (elapsed time %dms, remaining time %dms)\n", condition.getDescription(), condition.getElapsedTimeInMS(), condition.getRemainingTimeInMS())).
         await().atMost(TWO_SECONDS).until(new CountDown(5), is(equalTo(0)));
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

There's a built-in `ConditionEvaluationListener` for logging called <a href="http://static.javadoc.io/org.awaitility/awaitility/4.4.0/org/awaitility/core/ConditionEvaluationLogger.html">ConditionEvaluationLogger</a> that you can use like this:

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

If you only care about the timeout, `onTimeout(..)` is shorter than writing a listener, see the next section.

# Run code when an await times out

Since 4.4.0 you can give Awaitility a callback that runs when an await times out. It runs once, just before the `ConditionTimeoutException` is thrown. This is handy when you want to print logs, dump some state or take a screenshot before the test fails.

```java
await().atMost(10, SECONDS)
       .onTimeout(event -> env.printErrors())
       .untilAsserted(() -> assertThat(runQuery()).containsExactly("expected"));
```

The callback gets a `TimeoutEvent`. It has the same description as the exception message, the elapsed time and the alias:

```java
await("order is shipped").atMost(5, SECONDS)
       .onTimeout(event -> log.warn("{} after {} ms", event.getDescription(), event.getElapsedTimeInMS()))
       .until(() -> order.isShipped());
```

The callback is called in the same cases as `ConditionEvaluationListener#onTimeout`:

* The condition was not fulfilled within the `atMost` time.
* The condition was fulfilled earlier than the `atLeast` time. Then `event.isConditionIsFulfilled()` returns `true`.

It is not called when:

* The condition is fulfilled in time.
* The condition throws an exception that is not ignored. That exception is thrown as is.
* A fail-fast condition fails. You get a `TerminalFailureException` instead.

Good to know:

* The callback is kept when you call `conditionEvaluationListener(..)`, `logging()` or `logging(..)` before or after `onTimeout(..)`. The order does not matter.
* If you also have a condition evaluation listener, its `onTimeout` method is called first, then your callback.
* Calling `onTimeout(..)` again replaces the earlier callback. Passing `null` throws an `IllegalArgumentException`.
* If the callback throws an exception, you still get the `ConditionTimeoutException`. The callback's exception is added to it as a suppressed exception, so you can find it with `getSuppressed()`.
* If the listener's `onTimeout` throws, your callback still runs. You then get the listener's exception instead of the `ConditionTimeoutException`, and an exception from your callback is added to it as suppressed.
* The callback is set per await. There is no global default for it.

The Kotlin DSL has `onTimeout` as an infix function, see [Kotlin](Kotlin).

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

## Fail-fast reason with current state

A fixed reason like `"System crash"` tells you that the fail-fast condition triggered, but not what the system looked like at that moment. Since 4.4.0 you can use `failFastWithReason` and pass a `Supplier<String>` instead of a `String`. Awaitility then builds the reason when the fail-fast condition triggers:

```java
await().atMost(1, MINUTES)
       .failFastWithReason(() -> "Order failed, last known state: " + order.state(), () -> order.state() == FAILED)
       .until(() -> order.state() == SHIPPED);
```

If the order fails, you get a `TerminalFailureException` with a message such as `Order failed, last known state: FAILED (payment declined)`.

The supplier is only called when the fail-fast condition triggers. If the wait succeeds, or times out, the supplier is never called. So it's fine to put something slow or verbose in it, like dumping an object to a string.

It works the same way with a fail-fast assertion:

```java
await().atMost(1, MINUTES)
       .failFastWithReason(() -> "Workflow failed. Last known state:\n" + workflow.toPrettyString(),
                           () -> assertThat(workflow.get("phase")).isNotEqualTo("Failed"))
       .untilAsserted(...);
```

Here the assertion error is the cause of the `TerminalFailureException`.

Some details:

* If the supplier is `null` or returns `null`, Awaitility uses the reason it would use without one. That's `Fail fast condition triggered` for a condition and the assertion's own message for an assertion.
* If the supplier throws, you still get the `TerminalFailureException`. Its message is the default reason followed by a note that the supplier failed, and the supplier's exception is attached as a suppressed exception.
* The existing `failFast(String, ..)` methods work as before.

The Kotlin DSL has `failFast`, `failFastWithReason` and `failFastAsserted`, see [Kotlin](Kotlin).

# Android

Awaitility uses `java.time` (for example `java.time.Duration` and `java.time.temporal.ChronoUnit`). Android has these classes from API level 26 (Android 8.0). So instrumented tests (`androidTestImplementation`) that use Awaitility need a device or emulator with API level 26 or higher. On older devices the tests fail when Awaitility tries to load these classes. Local unit tests that run on the JVM (`testImplementation`) are not affected.

# Important
Awaitility does nothing to ensure thread safety or thread synchronization! This is your responsibility! Make sure your code is correctly synchronized or that you are using thread-safe data structures such as volatile fields or classes such as AtomicInteger and ConcurrentHashMap. 
 

# Links and code examples
  1. [Awaitility test case](https://github.com/awaitility/awaitility/blob/master/awaitility/src/test/java/org/awaitility/AwaitilityTest.java)
  1. [Awaitility test case Java 8](https://github.com/awaitility/awaitility/blob/master/awaitility-java8-test/src/test/java/org/awaitility/AwaitilityJava8Test.java)
  2. [Field supplier test case](https://github.com/awaitility/awaitility/blob/master/awaitility/src/test/java/org/awaitility/UsingFieldSupplierTest.java)
  3. [Atomic test case](https://github.com/awaitility/awaitility/blob/master/awaitility/src/test/java/org/awaitility/UsingAtomicTest.java)
  4. [Presentation](http://awaitility.googlecode.com/files/awaitility-khelg-2011.pdf) from [Jayway](http://www.jayway.com)'s KHelg 2011
