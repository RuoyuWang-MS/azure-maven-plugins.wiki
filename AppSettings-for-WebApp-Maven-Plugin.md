## Attributes

Property |  Description
---|---
PORT | Set the port forwarding for Linux JavaSE app services
JAVA_OPTS | Set the Java options for app services

###  PORT
``` xml
<build> 
    <plugins> 
      <plugin> 
        <groupId>com.microsoft.azure</groupId>  
          ...
          <appSettings>
              <!-- Set port for app service-->
              <property>
                  <name>PORT</name>
                  <value>8080</value>
              </property>
          </appSettings>
          ...
      </plugin>  
...
```
App Service 