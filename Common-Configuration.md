The three Maven Plugins for Azure Web App/Functions/Spring Cloud support below configuration properties.

Property | Required | Description | Version
---|---|---|---
`<subscriptionId>` | false | Specifies the target subscription.<br>Use this setting when you have multiple subscriptions in your authentication file. | WebApp:0.1.0  <br/>  Function:0.1.0 <br/> Spring:1.0.0
`<allowTelemetry>` | false | Specifies whether to allow this plugin to send telemetry data; default value is **true**. | WebApp:0.1.0  <br/>  Function:0.1.0 <br/> Spring:1.0.0
`<auth>`| false | Specifies auth configuration. For more infos, please refer [here](https://github.com/microsoft/azure-maven-lugins/wiki/Authentication#authentication)  | WebApp:0.1.0  <br/>  Function:0.1.0
`<httpProxyHost>`| false | Specifies http host name for the proxy. For more infos, please refer [here](https://github.com/microsoft/azure-maven-plugins/wiki/Proxy)  | WebApp:1.13.0  <br/>  Function:1.10.0
`<httpProxyPort>`| false | Specifies port number of the proxy.  | WebApp:1.13.0  <br/>  Function:1.10.0
`<authType>` | false | Specifies which authentication method to use, default value is **auto**. For more infos, please refer [here](https://github.com/microsoft/azure-maven-plugins/wiki/Authentication#authtype) | WebApp:1.9.0 
`<skip>` | false | Specifies whether to skip execution. Default value is **false**.| WebApp:0.1.4  <br/>  Function:0.1.0
