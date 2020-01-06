The three Maven Plugins for Azure Web App/Functions/Spring Cloud support below configuration properties.

Property | Required | Description
---|---|---
`<subscriptionId>` | false | Specifies the target subscription.<br>Use this setting when you have multiple subscriptions in your authentication file.
`<allowTelemetry>` | false | Specifies whether to allow this plugin to send telemetry data; default value is **true**.
`<authentication>`| false | Specifies which authentication method to use with Azure.<br>There are 4 supported methods, Values:[].
`<authType>` | false | Specifies which authentication method to use. Default value is **auto**.
`<failsOnError>` | false | Specifies whether to throw an exception when there are fatal errors during execution; the default value is **true**.<br>This setting helps prevent deployment failures from failing your entire Maven build.
`<skip>` | false | Specifies whether to skip execution. Default value is **false**.
