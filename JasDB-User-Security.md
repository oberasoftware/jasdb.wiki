JasDB has the ability to provide user based security with a granting model. In order to be able to use the functionality a few configuration settings need to be enabled. 

# Configuration #
1. First step in enabling security in the configuration file:
```
<Security Enabled="true">
```
2. When using REST, OAuth should be enabled as following, make sure the oauth attribute is set to true:
```
<Services>
   <Remote service="rest" port="7050" oauth="true">
      <Property Name="sslPort" Value="7051"/>
      <Property Name="sslKeystore" Value="/opt/keystore"/>
      <Property Name="sslKeystorePassword" Value="keystorePass"/>
   </Remote>
</Services>
```
4. In order to enable OAuth, SSL is required. Please make sure a keystore and keystore password are provided. A keystore can be generated as following:
```
keytool -keystore keystore -alias jasdb -genkey -keyalg RSA
```

## Credentials Provider ##
When using JasDB security the default credentials provider is based on local security mechanisms. This means the user data is stored in encrypted form in the JasDB metadata store. 

The local credentials provider will create on first usage a default user 'admin' with an empty password. This admin user can only be used from localhost.

# Using JasDB API #
The JasDB API has special facilities to login and authorize users. By default when starting JasDB for the first time with a local credentials provider the username 'admin' can be used with an empty password. This connectivity is only allowed from localhost.

## Connecting RestDBSession ##
The below fragment can be used to create a DB Session object, this shows a fragment using REST connectivity using the REST Client API see [[Java REST Client API]] and [[Java Client API]]
```
int sslPort = 7051
boolean validateSSLCerts = false; //true if SSL certificates should be validated, false if not
Credentials credentials = new BasicCredentials("admin", "")
new RestDBSession("default", "localhost", credentials, sslPort, validateSSLCerts);
```

## Granting objects ##
The granting model works based on object paths. In JasDB the following global object paths are available:
```
/  //global permissions on the DB
/instanceId   //allows operations on entire instance specified by instanceId
/instanceId/Bags    //allows operation on all bags in instanceId specified
/instanceId/Bags/bagName   //allows operations on the bag
/Users   //allows control of user management in case of local storage
/Grants  //allows control of granting and revoking
```

For all grants the following permission levels are available, check enum ```nl.renarj.jasdb.api.acl.AccessMode```:
```
NONE //no permissions
CONNECT //only connect, no read permissions
READ //only read data
WRITE //write data
UPDATE //mutate data
DELETE //remove data
ADMIN //allow all operations
```

## User and grant Management ##
After obtaining a session to the DB the Java Client API has the ability to manager users and the granted objects. The first step is to obtain the user administration API as following:
```
UserAdministration userAdministration = session.getUserAdministration();
```

### Creating Users ###
In order to create users the following operation can be executed in the user administration API:
```
String allowedHost = "*"; //* stands for all hosts, use specific host to restrict host access
userAdministration.addUser("myUserName", allowedHost, "myPassword");
```

*Please note that the user addition operation can only be executed by a user having sufficient write permissions on the '/Grants' and '/Users' object.*

### Deleting Users ###
In order to delete a user the following operation can be executed:
```
userAdministration.deleteUser("deleteUserName");
```
*Please note that the user deletion operation can only be executed by a user having sufficient delete permissions on the '/Grants' and '/Users' object.*

### Granting Users ###
By default when a user is added, the user has no grants meaning it will not be authorized to connect or do any modification operations on the DB. In order to grant a user the following operation can be done:
```
userAdministration.grant("myUser", "/", AccessMode.CONNECT); //grants connect permissions on the DB
userAdministration.grant("myUser", "/default", AccessMode.WRITE); //grants write permissions on instance default
userAdministration.grant("myUser", "/", AccessMode.ADMIN); //grants admin permissions on entire DB
userAdministration.grant("myUser", "/Users", AccessMode.ADMIN); //Grants User management permissions
userAdministration.grant("myUser", "/Grants", AccessMode.ADMIN); //Grants grant management permissions
```
*Please note that granting rights to a user requires the operation to be executed by a user having sufficient permissions on the '/Grants' object.*

### Revoking Users ###
In order to revoke permissions for a specific user on an object the following operation can be used:
```
userAdministration.revoke("myUser", "/"); //revoke all rights on the DB for the user
userAdministration.revoke("myUser", "/default"); //revoke all rights on instance default for the user
```