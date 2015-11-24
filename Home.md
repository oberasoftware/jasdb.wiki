This Wiki page contains all the information and documentation needed to get started with JasDB Enterprise. JasDB is an Java based document storage database that has the following features

* Run as embedded DB inside the JVM
* Json Document storage
* User security and granting model
* Optionally full in memory model
* REST interface
* Complete Querying functionality
* High concurrency environment
* Stackable components allow great flexibility
* Extensible

## Installation
We have the following configuration and installation details available:

* [[Installing and configuring JasDB]]
* [[JasDB User Security]]
* [[Securing DB with OAuth]]
* [[Using JasDB on Android devices]]
* [[Configuring REST Service]]
* [[Running inside Java process]]
* [[Using In memory indexes and storage]]

## JasDB UI
* [[JasDB UI Console]]

## API Usage
For details about using the API's look at the following detail pages:

* [[Object Entity Mapping API]]
* [[JasDB Definitions]]
* [[REST service]]
* [[Java Client API]]
* [[Java REST Client API]]

## Maven
If you are interested in using JasDB from your Java code, either by using the JasDB Java Rest or Local Client, all artefacts from 1.0 and above are available in **Maven Central**.

If you want to use the REST client for JasDB add the following dependency to your pom file:
```
<dependency>
   <groupId>com.oberasoftware</groupId>
   <artifactId>jasdb_restconnector</artifactId>
   <version>1.1.2</version>
</dependency>
```

When you want to run JasDB inside your application without using REST the following dependency is needed:
```
<dependency>
   <groupId>com.oberasoftware</groupId>
   <artifactId>jasdb_localservice</artifactId>
   <version>1.1.2</version>
</dependency>
```


For older version below namely 0.8 and below use the following repository:
```
<repository>
  <id>renarj-release</id>
  <name>Internal release repository</name>
  <url>https://raw.github.com/oberasoftware/jasdb_release/mvn-repo</url>
</repository>
```
