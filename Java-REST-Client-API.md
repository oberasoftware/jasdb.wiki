There is a Java REST Client API available based on the [[Java Client API]]. 

## Remote REST Client
JasDB has a special Java REST client wrapper that has the same API specifications as the in-process API. In order to create a session, the following code can be used:

```
DBSession session = new RestDBSession("default", "localhost", 7050);
session.createOrGetBag("MySpecialBag");
```

## Maven artifacts
```
<dependency>
    <groupId>com.oberasoftware</groupId>
    <artifactId>jasdb_restconnector</artifactId>
    <version>1.0</version>
</dependency>
```