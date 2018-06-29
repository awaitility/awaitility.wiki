Awaitility has a support module called `awaitility-kotlin` that contains a file called `AwaitilityKt` (in package `org.awaitility.kotlin` which contains some useful extension functions.

### `untilCallTo`

Import this extension function (`import org.awaitility.kotlin.untilCallTo`) and then you can write tests like this:

```kotlin
val myRepository : MyRepository = ...

// Wait until call to myRepository.count() is equal to 3
await().untilCallTo { myRepository.count() } matches { count -> count == 3 }
```

Use the following Maven dependency:

```xml
<dependency>
    <groupId>org.awaitility</groupId>
    <artifactId>awaitility-kotlin</artifactId>
    <version>${awaitility.version}</version>
</dependency>
```

## Example
* [Kotlin Example](https://github.com/awaitility/awaitility/blob/master/awaitility-kotlin/src/test/kotlin/org/awaitility/kotlin/KotlinTest.kt)