# Basic installation
To download and install JasDB, just follow these easy steps. Let's start with downloading [JasDB download](http://www.oberasoftware.com/downloads/)

## Windows installation
1. Unpack the zip file in your preferred folder
2. Ensure your have an environment variable called ```JAVA_HOME``` set, with the path to your latest java installation. The path may look something like this: ```c:\Java``` or ```c:\Program Files\Java```
3. By default JasDB will store all its data in the user home folder, if you want JasDB to store the data in another location you can set the following environment variable ```JASDB_HOME``` to a location where you want to store the JasDB data
4. Open a command prompt and go to the directory where the zip file is unpacked as defined in step 1
5. Start JasDB

### Starting JasDB
Use the following command inside your JasDB installation folder to start JasDB
```
start.bat
```

### Stopping JasDB
Use the following command inside your JasDB installation folder to stop JasDB
```
stop.bat
```

## Unix / OSX installation
1. Unpack the zip file in your preferred folder
2. Ensure your have an environment variable called JAVA_HOME set, with the path to your latest java installation. The path may look something like this: ```/opt/java```(Linux) or ```/Library/Java/JavaVirtualMachines/jdk1.7.x.jdk/Contents/Home```(OSX)
3. By default JasDB will store all its data in the user home folder, if you want JasDB to store the data in another location you can set the following environment variable ```JASDB_HOME``` to a location where you want to store the JasDB data
4. Open a shell and go to the directory where the zip file is unpacked as defined in step 1
5. Make sure you have execute permissions on start.sh and stop.sh script using:
```
chmod +x start.sh
```
```
chmod +x stop.sh
```

### Starting JasDB
Use the following command inside your JasDB installation folder to start JasDB
```
./start.sh
```

### Stopping JasDB
Use the following command inside your JasDB installation folder to stop JasDB
```
./stop.sh
```

# Post Installation steps #
After the installation there are some options to customise your JasDB installation, look at the following topics for more information:

* [[Configuring REST Service]]
* [[Configuring kernel modules]]
* [[JasDB User Security]]

# Start using JasDB #

* [[JasDB Definitions]]
* [[REST service]]
* [[Java Client API]]
* [[Java REST Client API]]