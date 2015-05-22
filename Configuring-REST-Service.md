## JasDB REST Configuration
In the JasDB configuration sample for the Enterprise version of JasDB there is a section specific for the REST webservice. In the sample you can specify the default ```http``` port that is used by JasDB.

In case JasDB with SSL is desired, the ```sslPort```, ```sslKeystore``` and ```sslKeystorePassword``` should be specified. The sslKeystore should be a fully absolute path towards the keystore. 

```
    <Services>
        <Remote service="rest" port="7050" oauth="false" Enabled="true">
            <!--<Property Name="sslPort" Value="7051"/>-->
            <!--<Property Name="sslKeystore" Value=""/>-->
            <!--<Property Name="sslKeystorePassword" Value=""/>-->
        </Remote>
    </Services>

```

## Enabling or Disabling REST Service
In order to fully disable the REST services the 'Enabled' attribute can simply be set to 'false'