# Release Notes 3.0.0

## Highlights

* Renamed the `until(Runnable)` method in `org.awaitility.core.ConditionFactory` to `untilAsserted(Runnable)` (see [backward incompatible changes](#backward-incompatible-changes) for more info)
* Moved [proxy](https://github.com/awaitility/awaitility/wiki/Usage#example-3---proxy-based-conditions) creation to a new project called "awaitility-proxy" which you have to depend on in addition to `awaitility` if you want to make use of this functionality. This means that Awaitility can be smaller for most users who are using Java 8 and doesn't require proxy conditions due to lambda expressions (see [backward incompatible changes](#backward-incompatible-changes) for more info).
* Migrated from CgLib to ByteBuddy for class proxies
* Catching throwable instead of exception in poll-scheduling thread
* Added root cause to ConditionTimeoutException when applicable so that one can more easily distinguish find where an error occurred (issue 67)
* Removed the need for the Awaitility poll scheduling thread which means that Awaitility only uses one thread by default
* Added ability to specify the executor service or thread to be used to perform condition evaluations (polling) by using `ConditionFactory#pollThread` or `ConditionFactory#pollExecutorService`, for example:

    ```java
    given().pollThread(Thread::new).await().atMost(1000, MILLISECONDS).until(() -> fakeRepository.getValue() == 1);
    ```

  Awaitility will now use the Thread created by in the `Thread::new` supplier when performing evaluation of the `() -> fakeRepository.getValue() == 1` lambda expression.

  It's also possible to configure Awaitility poll in the same thread as the test:

    ```java
    given().pollInSameThread().await().atMost(1000, MILLISECONDS).until(() -> fakeRepository.getValue() == 1);
    ```
  
  This is an advanced feature and you should be careful when combining `pollInSameThread` with conditions that wait forever (or a long time) since Awaitility cannot interrupt the thread when it's using the same thread as the test.


## Backward incompatible changes
* Awaitility now requires Java 6 (Java 5 was previously required)
* The package name has been changed to `org.awaitility` from `com.jayway.awaitility`. A simple search-and-replace should be enough when upgrading.
* The groupId has been updated to `org.awaitility` from `com.jayway.awaitility`. So if you previously had this in your `pom.xml`:

  ```xml
  <dependency>
      <groupId>com.jayway.awaitility</groupId>
      <artifactId>awaitility</artifactId>
      <version>${awaitility.version}</version>
  </dependency>
  ```

  you should now change to:

  ```xml
  <dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility</artifactId>
      <version>${awaitility.version}</version>
  </dependency>
  ```

## Minor changes
Refer to the [change log](http://github.com/awaitility/awaitility/raw/master/changelog.txt).