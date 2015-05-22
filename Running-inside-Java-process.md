In process is a mechanism that allows you to run JasDB as part of your Java process without having to run it on a remote server or as a separate process. This enables you to quickly store and retrieve data without any overhead of retrieval from a remote process.

The most important thing to keep in mind when running in process is that you also become responsible for the database lifecycle. This means when your application does a shutdown you need to shutdown the database as well to guarantee storage changes to be synced to the disk.

Also in process means that you cannot use the database from multiple programs at the same time. If any other process or program outside of your Java process wants to use the DB this is not possible, for this the Remote version needs to be used.

If you want to use JasDB inside your Java process either include all the jar files from the download, or you can include the maven dependency:
```
<dependency>
   <groupId>com.oberasoftware</groupId>
   <artifactId>jasdb_localservice</artifactId>
   <version>1.0</version>
</dependency>
```

### Application lifecycle ###
Very important note when running in process is that whenever your application or web app is shutting down that JasDB is also shutdown as well. Your can control the lifecycle of JasDB using the following lines of code:

```
//Forcible initialize JasDB, can also be lazy loaded on first session created
SimpleKernel.initializeKernel();
 
//There is a wait for shutdown method
SimpleKernel.waitForShutdown();
 
//shutting down JasDB on program end / web app shutdown
SimpleKernel.shutdown();
```
