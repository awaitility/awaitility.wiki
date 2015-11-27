# Installation

## Java DSL
Maven:

```xml
<dependency>
      <groupId>com.jayway.awaitility</groupId>
      <artifactId>awaitility</artifactId>
      <version>1.7.0</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testCompile 'com.jayway.awaitility:awaitility:1.7.0'
```

## Scala DSL
Maven:
```xml
<dependency>
      <groupId>com.jayway.awaitility</groupId>
      <artifactId>awaitility-scala</artifactId>
      <version>1.7.0</version>
      <scope>test</scope>
</dependency>
```

SBT:
```scala
val awaitility-scala = "com.jayway.awaitility" % "awaitility-scala" % "1.7.0"
```

Gradle:
```groovy
testCompile 'com.jayway.awaitility:awaitility-scala:1.7.0'
```

## Groovy DSL
Maven:
```xml
<dependency>
      <groupId>com.jayway.awaitility</groupId>
      <artifactId>awaitility-groovy</artifactId>
      <version>1.7.0</version>
      <scope>test</scope>
</dependency>
```

Grapes:
```groovy
@Grapes(
    @Grab(group='com.jayway.awaitility', module='awaitility-groovy', version='1.7.0')
) 
```

Gradle:
```groovy
testCompile 'com.jayway.awaitility:awaitility-groovy:1.7.0'
```

## Non-Maven / Gradle users
[Download](Downloads) <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-1.7.0.zip">Awaitility</a> and put it in your class-path. You may also need to download the <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-dependencies.zip">third-party dependencies</a> and put them in your classpath as well. Scala users must also download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-scala-1.7.0.zip">awaitility-scala</a> and Groovy users must download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-groovy-1.7.0.zip">awaitility-groovy</a>.

# Documentation
When you've successfully downloaded and configured Awaitility in your classpath please refer to the [user guide](Usage) for examples.