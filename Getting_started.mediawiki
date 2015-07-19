= Installation = 

== Java DSL ==
Maven:

```xml
<dependency>
      <groupId>com.jayway.awaitility</groupId>
      <artifactId>awaitility</artifactId>
      <version>1.6.3</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
compile 'com.jayway.awaitility:awaitility:1.6.3'
```

== Scala DSL ==
Maven:
```xml
<dependency>
      <groupId>com.jayway.awaitility</groupId>
      <artifactId>awaitility-scala</artifactId>
      <version>1.6.3</version>
      <scope>test</scope>
</dependency>
```

SBT:
```scala
val awaitility-scala = "com.jayway.awaitility" % "awaitility-scala" % "1.6.3"
```

Gradle:
```groovy
compile 'com.jayway.awaitility:awaitility-scala:1.6.3'
```

== Groovy DSL ==
Maven:
```xml
<dependency>
      <groupId>com.jayway.awaitility</groupId>
      <artifactId>awaitility-groovy</artifactId>
      <version>1.6.3</version>
      <scope>test</scope>
</dependency>
```

Grapes:
```groovy
@Grapes(
    @Grab(group='com.jayway.awaitility', module='awaitility-groovy', version='1.6.3')
) 
```

Gradle:
```groovy
compile 'com.jayway.awaitility:awaitility-groovy:1.6.3'
```

== Non-Maven / Gradle users ==
Download [http://dl.bintray.com/johanhaleby/generic/awaitility-1.6.3.zip Awaitility] and put it in your class-path. You may also need to download the [http://dl.bintray.com/johanhaleby/generic/awaitility-dependencies.zip third-party dependencies] and put them in your classpath as well. Scala users must also download [http://dl.bintray.com/johanhaleby/generic/awaitility-scala-1.6.3.zip awaitility-scala] and Groovy users must download [http://dl.bintray.com/johanhaleby/generic/awaitility-groovy-1.6.3.zip awaitility-groovy].

= Documentation =
When you've successfully downloaded and configured Awaitility in your classpath please refer to the [user guide](Usage) for examples.