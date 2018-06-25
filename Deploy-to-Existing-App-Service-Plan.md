The following configuration is applicable for below scenario:
- Web App on Linux
- Using existing App Service Plan
- Using Java 8 and Tomcat 8.5
- Using FTP to deploy **WAR** file to `/site/wwwroot/webapps/` directory in your Web App server

   ```xml
   <project>
      ...
      <build>
         <plugins>
            <plugin>
               <groupId>com.microsoft.azure</groupId>
               <artifactId>azure-webapp-maven-plugin</artifactId>
               <version>1.2.0</version>
               <configuration>
                  
                  <!-- Web App information -->
                  <resourceGroup>your-resource-group</resourceGroup>
                  <appName>your-app-name</appName>

                  <!-- Deploy Web App to the existing App Service Plan -->
                  <appServicePlanResourceGroup>plan-resource-group</appServicePlanResourceGroup>
                  <appServicePlanName>plan-name</appServicePlanName>
                  
                  <!-- Java Runtime Stack for Web App on Linux-->
                  <linuxRuntime>tomcat 8.5-jre8</linuxRuntime>
                  
                  <!-- FTP deployment -->
                  <deploymentType>ftp</deploymentType>
                  <!-- Resources to be deployed to your Web App -->
                  <resources>
                     <resource>
                        <!-- Where your artifacts are stored -->
                        <directory>${project.basedir}/target</directory>
                        <!-- Relative path to /site/wwwroot/ -->
                        <targetPath>webapps</targetPath>
                        <includes>
                           <include>*.war</include>
                        </includes>
                     </resource>
                  </resources>
               </configuration>
            </plugin>
            ...
         </plugins>
      </build>
   </project>
   ```