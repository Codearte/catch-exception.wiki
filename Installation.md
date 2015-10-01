Prerequisites
---

catch-exception *requires JDK 1.6* due to [a compiler issue of JDK 1.5](http://code.google.com/p/catch-exception/wiki/Jdk15CompilerIssue).

# Download 

catch-exception can be downloaded from [Maven Central](http://search.maven.org/#artifactdetails|eu.codearte.catch-exception|catch-exception|1.4.4|).

The Maven coordinates are
```xml
<dependency>
    <groupId>eu.codearte.catch-exception</groupId>
    <artifactId>catch-exception</artifactId>
    <version>1.4.4</version>
    <scope>test</scope> <!-- test scope to use it only in tests -->
</dependency>
```

If you want to catch throwables, use
```xml
<dependency>
    <groupId>eu.codearte.catch-exception</groupId>
    <artifactId>catch-throwable</artifactId>
    <version>1.4.4</version>
    <scope>test</scope> <!-- test scope to use it only in tests -->
</dependency>
```





Dependencies
---

Users who do not use Maven or another dependeny management tool have to manually download the libraries catch-exception depends on, namely Mockito and, optionally, Powermock.

## PowerMock


catch-exception *optionally* uses [Powermock](http://code.google.com/p/powermock/) in order to catch exceptions thrown by final classes.

The maven coordinates of that dependency are

```xml
<dependency>
  <groupId>org.powermock</groupId>
  <artifactId>powermock-module-junit4</artifactId>
  <version>1.6.1</version>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.powermock</groupId>
  <artifactId>powermock-api-mockito</artifactId>
  <version>1.6.1</version>
  <scope>test</scope>
</dependency>
```

