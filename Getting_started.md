# Installation

## Java DSL
Maven:

```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility</artifactId>
      <version>3.0.0</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility:3.0.0'
```

## Scala DSL
Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-scala</artifactId>
      <version>3.0.0</version>
      <scope>test</scope>
</dependency>
```

SBT:
```scala
val awaitility-scala = "org.awaitility" % "awaitility-scala" % "3.0.0"
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility-scala:3.0.0'
```

## Groovy DSL
Maven:
```xml
<dependency>
      <groupId>org.awaitility</groupId>
      <artifactId>awaitility-groovy</artifactId>
      <version>3.0.0</version>
      <scope>test</scope>
</dependency>
```

Grapes:
```groovy
@Grapes(
    @Grab(group='org.awaitility', module='awaitility-groovy', version='3.0.0')
) 
```

Gradle:
```groovy
testCompile 'org.awaitility:awaitility-groovy:3.0.0'
```

## Proxies

In order to use [proxy based conditions](Usage#example-3---proxy-based-conditions) you also need to depend on this library:

```xml
<dependency>
	<groupId>org.awaitility</groupId>
	<artifactId>awaitility-proxy</artifactId>
	<version>3.0.0</version>
        <scope>test</scope>
</dependency>
```

## Non-Maven / Gradle users
[Download](Downloads) <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-3.0.0.zip">Awaitility</a> and put it in your class-path. You may also need to download the <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-dependencies.zip">third-party dependencies</a> and put them in your classpath as well. Scala users must also download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-scala-3.0.0.zip">awaitility-scala</a> and Groovy users must download <a href="http://dl.bintray.com/johanhaleby/generic/awaitility-groovy-3.0.0.zip">awaitility-groovy</a>.

# Documentation
When you've successfully downloaded and configured Awaitility in your classpath please refer to the [usage guide](Usage) for examples.