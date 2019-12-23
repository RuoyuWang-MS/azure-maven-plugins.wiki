## Overview
Azure Maven plugin provides basic functions for all Azure maven plugins, for now mostly on authentication with Azure, eg: login.

## Prerequisites
Tool | Required Version
---|---
JDK | 1.8 
Maven | 3.x.x

## Usage
This plugin is usually automatically invoked by other Azure Maven plugins when no credential is provided. If need to use it manually, add the following dependency to your pom.xml.
```xml
<plugin>
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure-maven-plugin</artifactId>
    <!-- check Maven Central for the latest version -->
    <version>0.1.0</version>
</plugin>
```
