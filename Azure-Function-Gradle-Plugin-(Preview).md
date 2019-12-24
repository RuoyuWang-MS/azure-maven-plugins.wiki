> Azure Function Gradle Plugin is in alpha stage, API may changed or removed in stable releases.

# How to use gradle functions plugin

Note, in current version, only windows(local) is supported, please install latest gradle 6.0.1, and latest azure function cli.

## Step 1: prepare you azure function project

    ```
    mvn archetype:generate -DarchetypeGroupId=com.microsoft.azure -DarchetypeArtifactId=azure-functions-archetype 
    
    <Follow https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-java-maven to create your azure function java project(maven)>

    ```

## Step 2: go to your function project, copy the content of `build.gradle` to your azure function project:

```groovy
buildscript {
  repositories {
    mavenCentral()
    maven {
      url 'https://pkgs.dev.azure.com/azure-toolkits/Java/_packaging/azure-toolkits-maven/maven/v1'
      name 'azure-toolkits-maven'
    }
  }
  dependencies {
    classpath "com.microsoft.azure:azure-functions-gradle-plugin:0.1.0-SNAPSHOT"
  }
}

apply plugin: "java"
apply plugin: "com.microsoft.azure.azurefunctions"

group 'com.fabrikam.functions'
version '1.0-SNAPSHOT'
 
dependencies {
  implementation 'com.microsoft.azure.functions:azure-functions-java-library:1.3.1'
  testCompile 'org.mockito:mockito-core:2.23.4'
  testCompile 'org.junit.jupiter:junit-jupiter-api:5.4.2'
}

sourceCompatibility = '1.8'
targetCompatibility = '1.8'

repositories {
    mavenCentral()
}
 
azurefunctions {
    subscription = '685ba005-af8d-4b04-8f16-a7bf38b2eb5a'
    resourceGroup = 'java-functions-group'
    appName = 'fabrikam-functions-20191216104001380-01'
    pricingTier = 'Consumption'
    region = 'westus'
    runtime {
      os = 'windows'
    }
    appSettings {
        foo = 'bar'
    }

    authentication {
        type = 'azure-cli' 
    }
    localDebug = "transport=dt_socket,server=y,suspend=n,address=5005"
    deployment {
        type = 'run_from_blob'
    }
}
```

the content of settings.gradle：

```
rootProject.name = 'fabrikam-functions'
```


## Step 3: run `gradle jar --info`

This step is to test whether your local env is ready.

## Step 4: run `gradle azureFunctionsRun --stacktrace --info`

Test local run mojo behaviour like maven functions plugin


## Step 5: run `gradle azureFunctionsDeploy --stacktrace --info`

Test local deploy mojo behaviour like maven functions plugin
