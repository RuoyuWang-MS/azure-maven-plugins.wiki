## Overview
[![Maven Central](https://img.shields.io/maven-central/v/com.microsoft.azure/azure-webapp-maven-plugin.svg)](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.microsoft.azure%22%20AND%20a%3A%22azure-webapp-maven-plugin%22)
```xml
<plugin>
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure-webapp-maven-plugin</artifactId>
    <version>[Use the latest version above]</version>
</plugin>
```

The Maven Plugin for Azure App Service provides seamless integration into Maven projects,
and makes it easier for developers to deploy your applications to following types of [Azure Web App](https://docs.microsoft.com/en-us/azure/app-service/):
  - [Web App on Linux](https://docs.microsoft.com/azure/app-service-web/app-service-linux-intro)
  - [Web App on Windows](https://docs.microsoft.com/en-us/azure/app-service/app-service-web-overview)
  - [Web App for Containers](https://docs.microsoft.com/en-us/azure/app-service/containers/tutorial-custom-docker-image)

## Prerequisites

Tool | Required Version
---|---
JDK | 1.8 or above
Maven | 3.0 or above

## Common Questions

**Q: How can I deploy multi web app to one App Service with maven plugin?**

**A:** For tomcat app services, you could set different `<targetPath>` in `<resource>` to deploy multi app to one app service. [More details](https://github.com/microsoft/azure-maven-plugins/wiki/Azure-Web-App:-Configuration-Details#resource)