# Installation

## Java DSL
Maven:

```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility</artifactId>
      <version>3.1.4</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility:3.1.4'
```

## Kotlin DSL

The [Kotlin DSL](Kotlin) adds some useful extension functions (it's not required to use Awaitility from Kotlin).

Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-kotlin</artifactId>
      <version>3.1.4</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility-kotlin:3.1.4'
```

## Scala DSL
Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-scala</artifactId>
      <version>3.1.4</version>
      <scope>test</scope>
</dependency>
```

SBT:
```scala
val awaitility-scala = "org.awaitility" % "awaitility-scala" % "3.1.4"
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility-scala:3.1.4'
```

## Groovy DSL
Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-groovy</artifactId>
      <version>3.1.4</version>
      <scope>test</scope>
</dependency>
```

Grapes:
```groovy
@Grapes(
    @Grab(group='org.awaitility', module='awaitility-groovy', version='3.1.4')
) 
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility-groovy:3.1.4'
```

## Proxies

In order to use [proxy based conditions](Usage#example-3---proxy-based-conditions) you also need to depend on this library:

```xml
<dependency>
  <groupId>org.awaitility</groupId>
  <artifactId>awaitility-proxy</artifactId>
  <version>3.1.4</version>
    <scope>test</scope>
</dependency>
```

## Non-Maven / Gradle users
[Download](Downloads) <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-3.1.4.zip">Awaitility</a> and put it in your class-path. You may also need to download the <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-dependencies-3x.zip">third-party dependencies</a> and put them in your classpath as well. Scala users must also download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-scala-3.1.4.zip">awaitility-scala</a> and Groovy users must download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-groovy-3.1.4.zip">awaitility-groovy</a>. Kotlin users may download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-kotlin-3.1.4.zip">awaitility-kotlin</a> for additional extension functions. To use [proxy based conditions](Usage#example-3---proxy-based-conditions) you also need to download [this](http://dl.bintray.com/johanhaleby/generic/awaitility-proxy-3.1.4.zip) file.

# Documentation
When you've successfully downloaded and configured Awaitility in your classpath please refer to the [usage guide](Usage) for examples.
