# Release Notes 4.0.0

2019-08-30

## Highlights

* Awaitility now requires Java 8+. This means that a lot of code could be removed internally as well as updating/adding API methods. 
* Awaitility now uses `java.time.Duration` (available in Java 8+) instead of the custom `org.awaitility.Duration` (see [backward incompatible changes](#backward-incompatible-changes) for more info). 
* Scala support has been upgraded to Scala 2.13 (requires Java 8+)
* Groovy has been upgraded to 2.5 (requires Java 8+)
* Removed the awaitility-proxy module since it's no longer required when using Java 8+
* Hamcrest is update from version 1.3 to 2.1.
* Better handling of InterruptedException's using code from Guava (Uninterruptibles#sleepUninterruptibly) (issue 134)
* Added support for Adder's. For example: `await().untilAdder(myLongAdder, equalTo(5L))`
* Added support for Accumulators's. For example: `await().untilAccumulator(myLongAccumulator, equalTo(5L))`


## Backward incompatible changes

* Removed the awaitility-proxy module since it's no longer required when using Java 8+.
* Removed the `org.awaitility.core.Predicate` interface, use `java.util.function.Predicate` instead.
* Removed the `org.awaitility.core.BiFunction` interface, use `java.util.function.BiFunction` instead.
* Removed the `org.awaitility.core.Supplier` interface, use `java.util.function.Supplier` instead.
* Replaced `IllegalStateException` with `IllegalArgumentException` when constructing erroneous `ConditionSettings`
* Removed `org.awaitility.Duration`, use `java.time.Duration` instead. Constants such as `ONE_SECOND`, `TWO_HUNDRED_MILLISECONDS` etc have been moved to `org.awaitility.Durations`.

## Minor changes
Refer to the [change log](http://github.com/awaitility/awaitility/raw/master/changelog.txt).