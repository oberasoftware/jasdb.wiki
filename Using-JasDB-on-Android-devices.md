From the 0.8 version of JasDB and higher support for Android has been added in JasDB. When running JasDB on android the files get stored in the application data folder '/data/data/appname/'. The API to use JasDB is equal to the regular [[Java Client API]].

## Libraries
The libraries for using Android are provided in the Enterprise download in the folder called 'androidlibs'. These libraries should be deployed with your Android Application. 

### Maven dependency
It is also possible to use a maven artifact to import the JasDB Android version:
```
<dependency>
   <groupId>com.oberasoftware</groupId>
   <artifactId>jasdb_android</artifactId>
   <version>${jasdb.version}</version>
</dependency>
```

## API Usage
In order to start using the Java Client API, the following code can be used to start an Android DB Session in your Android Activity:
```
DBSession session = new AndroidDBSession(getApplicationContext());
```
_Notice the getApplicationContext() which provides the Android App context to JasDB._

See the below example on how to add an entity to the JasDB bag 'bag1' using Android DB Session and query for the result
```
DBSession session = new AndroidDBSession(getApplicationContext());
EntityBag bag = session.createOrGetBag("bag1");
String documentedId = bag.addEntity(new SimpleEntity().addProperty("testProperty", "SimpleValue")).getInternalId();

Log.i(ACTIVITY_NAME, "Found entity: " + SimpleEntity.toJson(bag.getEntity(documentedId)));
```

Make sure the DB Session and DB itself are shutdown cleanly on app shutdown using the below commands:
```
//close session and shutdown DB
session.closeSession();
SimpleKernel.shutdown();
```