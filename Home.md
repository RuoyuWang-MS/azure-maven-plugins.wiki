# Welcome
Welcome to Azure Maven Plugins Wiki! Here you can learn how to deploy your Maven projects to various Azure platforms for Java developers:
- [Azure Web App](https://docs.microsoft.com/en-us/azure/app-service/)
  - [Web App on Windows](https://docs.microsoft.com/en-us/azure/app-service/)
  - [Web App on Linux](https://docs.microsoft.com/en-us/azure/app-service/containers/)
  - [Web App for Containers](https://docs.microsoft.com/en-us/azure/app-service/containers/quickstart-docker)
```xml
<plugin>
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure-webapp-maven-plugin</artifactId>
    <!-- check Maven Central for the latest version -->
    <version>1.8.0</version>
</plugin>
```
- [Azure Functions](https://docs.microsoft.com/en-us/azure/azure-functions/)
```xml
<plugin>
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure-functions-maven-plugin</artifactId>
    <!-- check Maven Central for the latest version -->
    <version>1.3.2</version>
</plugin>
```
- [Azure Spring Cloud](https://docs.microsoft.com/en-us/azure/spring-cloud/)
```xml
<plugin>
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure-spring-cloud-maven-plugin</artifactId>
    <!-- check Maven Central for the latest version -->
    <version>1.0.0</version>
</plugin>
```