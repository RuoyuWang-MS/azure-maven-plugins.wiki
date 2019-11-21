## `azure-webapp:deploy`
- Deploy artifacts or docker container image to an Azure Web App based on your configuration.<br>If the specified Web App does not exist, it will be created.
- Configuration:
    Common configurations of all Maven Plugins for Azure can be found [here](../docs/common-configuration.md).    

    > Using v2 schema is recommended. Please click [here](v1-schema.md) if you want to find more details about v1 schema (deprecated).

    Property | Required | Description | Version
    ---|---|---|---
    `<schemaVersion>` | false | Specify the version of the configuration schema. Supported values are: `v1`, `v2`. | 1.5.2
    `<resourceGroup>` | true | Azure Resource Group for your Web App. | 0.1.0+
    `<appName>` | true | The name of your Web App. | 0.1.0+
    [`<region>`](#region) | false | Specifies the region where your Web App will be hosted; the default value is **westeurope**. All valid regions at [Supported Regions](#region) section. | 0.1.0+
    [`<pricingTier>`](#pricingtier) | false | The pricing tier for your Web App. The default value is **P1V2**.| 0.1.0+
    `<deploymentSlot>` | false | The deployment slot to deploy your application. You could find detail samples for deployment slot at [here](../docs/web-app-samples.md).| 1.3.0+
    `<appServicePlanResourceGroup>` | false | The resource group of the existing App Service Plan. If not specified, the value defined in `<resourceGroup>` will be used by default. | 1.0.0+
    `<appServicePlanName>` | false | The name of the existing App Service Plan. | 1.0.0+
    `<appSettings>` | false | Specifies the application settings for your Web App. You could find detail samples for appsettings at [here](../docs/web-app-samples.md). | 0.1.0+
    `<stopAppDuringDeployment>` | false | To stop the target Web App or not during deployment. This will prevent deployment failure caused by IIS locking files. | 0.1.4+
    [`<runtime>`](#runtimesetting) | true | The runtime environment configuration, you could see the detail [here](#runtimesetting). | 0.1.0+
    [`<deployment>`](#deploymentsetting) | true | The deployment configuration, you could see the details [here](#deploymentsetting). | 0.1.0+


- <a name=runtimesetting></a> Runtime settings 

    Supported `<os>` values are *Linux*, *Windows* and *Docker*.    

    The runtime settings of v2 configuration could be omitted if users specify an existing Web App in the configuration and just want to do the deployment directly.
    ```xml
    <configuration>        
        <runtime>
            <os>Linux</os>
            <javaVersion>jre8</javaVersion>
            <webContainer></webContainer>
        </runtime>        
    </configuration>
    ```

    ```xml
    <configuration>
        <runtime>
            <os>Docker</os>
            <!-- only image is required -->
            <image>[hub-user/]repo-name[:tag]</image>
            <serverId></serverId>
            <registryUrl></registryUrl>
        </runtime>
    </configuration>
    ```
- <a name=deploymentsetting></a> Deployment settings

    Users don't need to care about the deployment type in v2 configuration.
    Just configure the resources to deploy to the Web App.

    It will use the [zip deploy](https://github.com/projectkudu/kudu/wiki/Deploying-from-a-zip-file) for fast and easy deploy.
    But if the artifact(s) are war package(s), [war deploy](https://github.com/projectkudu/kudu/wiki/Deploying-WAR-files-using-wardeploy) will be used.
    Mix deploying war packages and other kinds of artifacts is not suggested and will cause errors.
    ```xml
    <configuration>
        ...
        <deployment>
         <resources>
          <resource>
            <directory>${project.basedir}/target</directory>
            <includes>
               <include>*.jar</include>
            </includes>            
          </resource>
         </resources>
        </deployment>
    </configuration>
    ```