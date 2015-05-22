There is a JasDB Console UI available for basic administration tasks. The console is by default disabled for security purposes and should not be enabled in production setups.

In order to enable the console the following settings needs to be done in your jasdb.xml:
```
    <Services>
        <Remote service="console" port="7052" Enabled="true">
        </Remote>
        <Remote service="rest" port="7050" oauth="false" Enabled="true">
            <!--<Property Name="sslPort" Value="7051"/>-->
            <!--<Property Name="sslKeystore" Value=""/>-->
            <!--<Property Name="sslKeystorePassword" Value=""/>-->
        </Remote>
    </Services>
```

The console UI depends on the REST service and acts as a user of the REST API for all operations, so in order to function the REST service needs to be enabled as is configured in above example.

After enabling the Console UI it will be available on the default port 7052 on the following address:
```
http://localhost:7052/
```
