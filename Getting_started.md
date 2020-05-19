# Installation

## Java DSL
Maven:

```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility</artifactId>
      <version>4.0.3</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testImplementation 'org.awaitility:awaitility:4.0.3'
```

Note that Android developers may wish to replace `testImplementation` with `androidTestImplementation`. 

## Kotlin DSL

The [Kotlin DSL](Kotlin) adds some useful extension functions (it's not required to use Awaitility from Kotlin).

Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-kotlin</artifactId>
      <version>4.0.3</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testImplementation 'org.awaitility:awaitility-kotlin:4.0.3'
```

## Scala DSL
Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-scala</artifactId>
      <version>4.0.3</version>
      <scope>test</scope>
</dependency>
```

SBT:
```scala
val awaitility-scala = "org.awaitility" % "awaitility-scala" % "4.0.3"
```

Gradle:
```groovy
testImplementation 'org.awaitility:awaitility-scala:4.0.3'
```

## Groovy DSL
Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-groovy</artifactId>
      <version>4.0.3</version>
      <scope>test</scope>
</dependency>
```

Grapes:
```groovy
@Grapes(
    @Grab(group='org.awaitility', module='awaitility-groovy', version='4.0.3')
) 
```

Gradle:
```groovy
testImplementation 'org.awaitility:awaitility-groovy:4.0.3'
```

## Non-Maven / Gradle users
[Download](Downloads) <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-4.0.3.zip">Awaitility</a> and put it in your class-path. You may also need to download the <a href="https://search.maven.org/remotecontent?filepath=org/hamcrest/hamcrest/2.1/hamcrest-2.1.jar">Hamcrest 2.1</a> and put it in your classpath as well. Scala users must also download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-scala-4.0.3.zip">awaitility-scala</a> and Groovy users must download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-groovy-4.0.3.zip">awaitility-groovy</a>. Kotlin users may download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-kotlin-4.0.3.zip">awaitility-kotlin</a> for additional extension functions.

# Documentation
When you've successfully downloaded and configured Awaitility in your classpath please refer to the [usage guide](Usage) for examples.
