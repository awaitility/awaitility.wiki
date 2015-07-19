# Groovy API

We have also added a Groovy API that allows you to write 

```groovy
await().until { numberOfReceivedMessages() > 3 }
```

== Groovy 2.3 and above ==
Implement the `AwaitilityTrait` that is provided in the awaitility-groovy module. Example:

```groovy
class AwaitilityTraitTest implements AwaitilityTrait {

  @Test
  def void groovyClosureSupport()  {
    ... 

    await().until { numberOfReceivedMessages() > 3 }
  }
}
```

## Groovy 2.2 and below
Extend or mixin the `AwaitilitySupport` class that is provided in the awaitility-groovy module. Example:

```groovy
@Mixin(AwaitilitySupport)
class AwaitilitySupportTest {

  @Test
  def void groovyClosureSupport()  {
    ... 

    await().until { numberOfReceivedMessages() > 3 }
  }
}
```

## Use the following Maven dependency

```xml
<dependency>
    <groupId>com.jayway.awaitility</groupId>
    <artifactId>awaitility-groovy</artifactId>
    <version>${awaitility.version}</version>
</dependency>
```

# Example
1. <a href="https://github.com/jayway/awaitility/blob/master/awaitility-groovy/src/test/groovy/com/jayway/awaitility/groovy/AwaitilityTraitTest.groovy">Groovy Trait Example</a>
2. <a href="http://github.com/jayway/awaitility/blob/master/awaitility-groovy/src/test/groovy/com/jayway/awaitility/groovy/AwaitilitySupportTest.groovy">Groovy Mixin Example</a>