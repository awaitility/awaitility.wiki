# Release Notes 2.0.0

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


`Awaitility.callTo` has been renamed to `Awaitility.to` which should be used together with the new `untilCall` method. I.e. instead of writing:

```java
await().until( callTo(myObject).myMethod(), equalTo(2) ); // Syntax up until Awaitility 1.2.1
```
you write 

```java
await().untilCall( to(myObject).myMethod(), equalTo(2) ); // Syntax Awaitility 
```

## Other notable changes
* Awaitility now supports field suppliers using the new `fieldIn` construct, e.g.:
```java
await().until(fieldIn(myObject).ofType(int.class), equalTo(
```
* Awaitility now has [Scala](Scala) support:
```scala
await until { myObject.myMethod == 2 }
```

## Minor changes
Refer to the [change log](http://github.com/jayway/awaitility/raw/master/changelog.txt).