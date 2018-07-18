## Prerequisites:
* Install the newest code into local Maven repo - the newest code is in `develop` branch
* Prepare a webapp maven project
* change the maven plugin version to the newest one.

## azure-webapp:deploy
 > Note: Usage can be found at: https://github.com/Microsoft/azure-maven-plugins/blob/master/docs/web-app-samples.md 

#### Can deploy to Web App on Windows
  * Can create Web App if it does not exist
  * Can report error if deploy Windows web application to non Windows Web App
  * Can update application settings
  * Can deploy through `ftp` deployment type
  * Can deploy through `jar` deployment type
  * Can deploy through `war` deployment type
    * Can deploy to ROOT
    * Can deploy to other context path
    * Can specify the war file location
  * Can access Web App Url

#### Can deploy to Deployment Slot on Windows
  * Can report error if Web App does not exist
  * Can report error if deploy Windows web application to Deployment Slot of non Windows Web App
  * Can create Deployment Slot if it does not exist
    * Can create new Deployment Slot without any configuration when `configurationSource` set to `new`
    * Can create new Deployment Slot and copy parent web app configuration when `configurationSource` set to `new`
    * Can create new Deployment Slot and copy configuration from other slot when `configurationSource` set to other slot name
    * Can report error if `configurationSource` set to a non existing slot name
    * Can create new Deployment Slot and copy parent web app configuration when `configurationSource` is not specified
  * Can update Web App application settings
  * Can deploy through `ftp` deployment type
  * Can deploy through `jar` deployment type
  * Can deploy through `war` deployment type
    * Can deploy to ROOT
    * Can deploy to other context path
    * Can specify the war file location
  * Can access Deployment Slot Url

#### Can deploy to Web App on Linux
  * Can create Web App if it does not exist
  * Can report error if deploy Linux web application to non Linux Web App
  * Can update application settings
  * For `tomcat` runtime:
    * Can deploy through `ftp` deployment type
    * Can deploy through `war` deployment type
      * Can deploy to ROOT
      * Can deploy to other context path
      * Can specify the war file location
  * For `jre8` runtime:
    * Can deploy through `ftp` deployment type. [Example](https://github.com/Microsoft/azure-maven-plugins/blob/develop/docs/web-app-samples.md#web-app-on-linux-jre8)
  * Can access Web App Url

#### Can deploy to Deployment Slot on Linux
  * Can report error if Web App does not exist
  * Can report error if deploy Linux web application to Deployment Slot of non Linux Web App
  * Can create Deployment Slot if it does not exist
    * Can create new Deployment Slot without any configuration when `configurationSource` set to `new`
    * Can create new Deployment Slot and copy parent web app configuration when `configurationSource` set to `new`
    * Can create new Deployment Slot and copy configuration from other slot when `configurationSource` set to other slot name
    * Can report error if `configurationSource` set to a non existing slot name
    * Can create new Deployment Slot and copy parent web app configuration when `configurationSource` is not specified
  * Can update Web App application settings
  * For `tomcat` runtime:
    * Can deploy through `ftp` deployment type
    * Can deploy through `war` deployment type
      * Can deploy to ROOT
      * Can deploy to other context path
      * Can specify the war file location
  * For `jre8` runtime:
    * Can deploy through `ftp` deployment type. [Example](https://github.com/Microsoft/azure-maven-plugins/blob/develop/docs/web-app-samples.md#web-app-on-linux-jre8)
  * Can access Deployment Slot Url

#### Can deploy to Web App on Linux with public DockerHub container image
  * Can create Web App if it does not exist
  * Can report error if target Web App is not Linux Web App
  * Can update application settings
  * Can access Web App Url

#### Can deploy to Deployment Slot on Linux with public DockerHub container image
  * Can report error if Web App does not exist
  * Can report error if target Web App is not Linux Web App
  * Can create Deployment Slot if it not exist
    * Can create new Deployment Slot without any configuration when `configurationSource` set to `new`
    * Can create new Deployment Slot and copy parent web app configuration when `configurationSource` set to `new`
    * Can create new Deployment Slot and copy configuration from other slot when `configurationSource` set to other slot name
    * Can report error if `configurationSource` set to a non existing slot name
    * Can create new Deployment Slot and copy parent web app configuration when `configurationSource` is not specified
  * Can update Web App application settings
  * Can access Deployment Slot Url
#### Can deploy to Web App on Linux with private DockerHub container image
  * Can create Web App if it does not exist
  * Can update application settings
  * Can access Web App Url

#### Can deploy to Deployment Slot on Linux with private DockerHub container image
  * Can report error if Web App does not exist
  * Can report error if target Web App is not Linux Web App
  * Can create Deployment Slot if it does not exist
    * Can create new Deployment Slot without any configuration when `configurationSource` set to `new`
    * Can create new Deployment Slot and copy parent web app configuration when `configurationSource` set to `new`
    * Can create new Deployment Slot and copy configuration from other slot when `configurationSource` set to other slot name
    * Can report error if `configurationSource` set to a non existing slot name
    * Can create new Deployment Slot and copy parent web app configuration when `configurationSource` is not specified
  * Can update Web App application settings
  * Can access Deployment Slot Url
> Note: How to set up docker auth in Maven settings: https://stackoverflow.com/a/39924695/6756246

#### Can deploy to Web App on Linux with docker container image in private container registry
  * Can create Web App if it does not exist
  * Can report error if target Web App is not Linux Web App
  * Can update Application settings
  * Can access Web App Url

#### Can deploy to Deployment Slot on Linux with docker container image in private container registry
  * Can create Deployment Slot if it does not exist
  * Can report error if target Web App is not Linux Web App
  * Can update application settings
  * Can access deployment Slot url

#### Can deploy Web App to existing App Service Plan. [Example](https://github.com/Microsoft/azure-maven-plugins/blob/cs/readme/docs/web-app-samples.md#existing-app-service-plan)