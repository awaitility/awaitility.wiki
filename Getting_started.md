# Installation

## Java DSL
Maven:

```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility</artifactId>
      <version>2.0.0</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility:2.0.0'
```

## Scala DSL
Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-scala</artifactId>
      <version>2.0.0</version>
      <scope>test</scope>
</dependency>
```

SBT:
```scala
val awaitility-scala = "org.awaitility" % "awaitility-scala" % "2.0.0"
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility-scala:2.0.0'
```

## Groovy DSL
Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-groovy</artifactId>
      <version>2.0.0</version>
      <scope>test</scope>
</dependency>
```

Grapes:
```groovy
@Grapes(
    @Grab(group='org.awaitility', module='awaitility-groovy', version='2.0.0')
) 
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility-groovy:2.0.0'
```

## Non-Maven / Gradle users
[Download](Downloads) <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-2.0.0.zip">Awaitility</a> and put it in your class-path. You may also need to download the <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-dependencies.zip">third-party dependencies</a> and put them in your classpath as well. Scala users must also download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-scala-2.0.0.zip">awaitility-scala</a> and Groovy users must download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-groovy-2.0.0.zip">awaitility-groovy</a>.

# Documentation
When you've successfully downloaded and configured Awaitility in your classpath please refer to the [usage guide](Usage) for examples.