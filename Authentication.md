## Authentication
All the Azure Maven plugins share the same authentication logic. There are 4 authentication methods by priority order:
1. [Service Principles in plugin configuration](#service-principles-in-plugin-configuration)
1. [Service Principles in settings.xml](#service-principles-in-settings.xml) (Recommended for production use)
1. [Maven Plugin for Azure Account](#maven-plugin-for-azure-account) (Default if no other method are used)
1. [Azure CLI](#azure-cli)

For example, if you have not only Service Principles configured in your plugin configuration, but also Azure CLI installed and logged in, the Azure Maven plugins will use the Service Principles in your plugin configuration.

If no credential found, Azure Maven plugins will automatically log you in with the third method like OAuth or DeviceLogin provided by Maven Plugin for Azure Account.

### AuthType (Coming soon, will start from Web App 1.9.0)
You can specify which authentication method to use with `<authType>` in Maven configuration, the default value is **auto**, and here are all the valid values
- service_principal
    * Will use credential specified in plugin configuration or Maven settings.xml, this is also the first priority authentication method in `auto`
- azure_auth_maven_plugin
    * Will use credential provided by Azure Auth Maven Plugin, it will first consume existing secret files, and will guide you auth with Oath or Device Login if you hadn't authenticated with Auth Maven Plugin before. 
- azure_cli
    * Will use credential provided by Azure CLI, this could also be used in Azure Cloud Shell.
- auto
    * Will try all the auth methods in the following sequence: service_principal, azure_auth_maven_plugin(existing secret files), azure_cli, azure_auth_maven_plugin

> Maven plugin will only try the specific authentication method(except `auto`) if `<AuthType>` is set in configuration. 

### Service Principles in plugin configuration
Follow the instructions in [Create the service principal](https://docs.microsoft.com/cli/azure/create-an-azure-service-principal-azure-cli#create-the-service-principal) to create a service principal which will be used to authenticate with Azure.

Use service principals in \<configuration> section of azure plugins like *azure-spring-cloud-maven-plugin* in `pom.xml`, for example:
```xml
<configuration>
    <auth>            
        <client>df4d03fa-135b-4b7b-932d-2f2ba6449792</client>
        <tenant>72f988bf-86f1-41af-91ab-2d7cd011db47</tenant>
        <key>xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx</key>
        <environment>AZURE</environment>
    </auth>
</configuration>
```
Where the values for the configuration properties are listed in the following table:
   
   Property | Required | Description
   ---|---|---
   client | true | Specifies the Client ID of your service principal.
   tenant | true | Specifies the Tenant ID of your service principal.
   key | false | Specifies the password if your service principal uses password authentication.
   certificate | false | Specifies the absolute path of your certificate if your service principal uses certificate authentication.<br>**Note**: Only PKCS12 certificates are supported.
   certificatePassword | false | Specifies the password for your certificate, if there is any.
   environment | false | Specifies the target Azure cloud environment; the default value is **AZURE**.<br>The possible values are: <br>- `AZURE`<br>- `AZURE_CHINA`<br>- `AZURE_GERMANY`<br>- `AZURE_US_GOVERNMENT`

### Service Principles in settings.xml
It is recommended to store Service Principals above in Maven `settings.xml`. You can use *client* and *key*(alternatively you can use *certificate* and *certificatePassword*), you can use maven to protect the *key* and *certificatePassword*, in the following sample, the *key* is encrypted by maven.

```xml
<server>
   <id>azure-auth</id>
   <configuration>
       <client>df4d03fa-135b-4b7b-932d-2f2ba6449792</client>
       <tenant>72f988bf-86f1-41af-91ab-2d7cd011db47</tenant>
       <key>{FK5V3AXt9j...dq4g==}</key>
       <environment>AZURE</environment>
   </configuration>
</server>
```

> Note: The maven `settings.xml` file might be in a path like the following examples:
>   * `/etc/maven/settings.xml`
>   * `%ProgramFiles%\apache-maven\3.5.0\conf\settings.xml`
>   * `$HOME/.m2/settings.xml`

in *pom.xml*, the server id is referenced in *serverId*(please be aware that the \<auth> configuration is not supposed to be specified in azure maven plugin, but feature plugins like azure spring plugin).
```xml
<configuration>
     <auth>
         <serverId>azure-auth</serverId>
      </auth>
</configuration>
```

> Note:  <br>If you specify both `<serverId>` and other configurations like `<client>` and `<tenant>` in last chapter,  only `<serverId>` will be used, you may be reported by an error if you specified a wrong serverId.
>        <br>In `pom.xml`, you can not use maven encrypted values.

### Maven Plugin for Azure Account
This method use `azure:login` maven goal from azure-maven-plugin. Check [here](https://github.com/microsoft/azure-maven-plugins/wiki/Azure-Maven-Plugin) for details.

It will detect whether a browser is available and open the browser or print a device-login url/code, you can continue the sign-in process through the browser or device-login url. After login, it is strongly recommended to set the default subscription through the azure:select-subscription goal if you have multiple subscriptions, otherwise the first subscription will be taken as the default subscription. After you login success, an authentication refresh token is generated by Azure and stored at `$HOME/.azure/azure-login.json`, please protect that file.

### Azure CLI
   Install the Azure CLI 2.0 by following the instructions in the [Install Azure CLI 2.0](https://docs.microsoft.com/cli/azure/install-azure-cli) article.
   - Run the following commands to log into your Azure subscription：
```
    $ az login
    $ az account set --subscription <put your subscription guid here>
```
This will create credential files under `$HOME/.azure/` that Azure Maven plugins will automatically consume if no any other credentials provided, or you may specify to use Azure CLI credential with following configuration

```xml
<configuration>
     <authType>azure_cli</authType>
</configuration>
```

## Subscription
Please specific which subscription to use if you have multi subscription in your Azure account,here are the methods to set subscription in priority order.
1. Set `<subscriptionId>` in maven configuration, this could be used for all auth methods.


    ```
    <configuration>
    ...
        <subscriptionId>${YOUR_SUBSCRIPTION_ID}</subscriptionId>
    ...
    </configuration>
    ```
2. Set default subscription of correspond auth methods
    - Azure CLI : you could use `az account set -s <subscriptionId>` to set the subscription of azure cli.
    - Maven Plugin for Azure Account : you could use `mvn azure:select-subscripion` to set the default subscription for azure maven plugin.
3. If none of above method applied, Maven plugins will use the first subscription returned by Azure as the subscription, and a warning message will be shown in this case.
> Subscription is required for azure resource management and exception will be thrown if no available subscription is founded in current account, you may start a free account [here](https://azure.microsoft.com/en-us/free/)