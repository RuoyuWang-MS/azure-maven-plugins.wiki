## Web App (on Linux) with Java 8 and FTP deployment
The following configuration is applicable for below scenario:
- Referencing `<serverId>` in Maven's `settings.xml` to authenticate with Azure
- Web App on Linux
- Using Java 8
- Using FTP to deploy an executable jar file to `/site/wwwroot/` directory in your Web App server
  > Note: Please make sure your jar file name is `app.jar`, this is the name that Web App server will search and execute.
- Add Application Settings to your Web App
  > Note: Currently we need to make sure the `JAVA_OPTS` contains `-Djava.security.egd=file:/dev/./urandom`, otherwise the Web App might not successfully start up.

   ```xml
   <project>
      ...
      <build>
         <finalName>app</finalName>
         <plugins>
            <plugin>
               <groupId>com.microsoft.azure</groupId>
               <artifactId>azure-webapp-maven-plugin</artifactId>
               <version>1.2.0</version>
               <configuration>
                  <!-- Referencing <serverId> in Maven's settings.xml to authenticate with Azure -->
                  <authentication>
                    <serverId>azure-auth</serverId>
                  </authentication>
                  
                  <!-- Web App information -->
                  <resourceGroup>your-resource-group</resourceGroup>
                  <appName>your-app-name</appName>
                  <!-- <region> and <pricingTier> are optional. They will be used when creating new App Service Plan -->
                  <region>westus</region>
                  <pricingTier>S1</pricingTier>
                  
                  <!-- Java Runtime Stack for Web App on Linux -->
                  <linuxRuntime>jre8</linuxRuntime>
                  
                  <!-- This is to make sure the jar file can be released at the server side -->
                  <stopAppDuringDeployment>true</stopAppDuringDeployment>
                  
                  <!-- FTP deployment -->
                  <deploymentType>ftp</deploymentType>
                  <!-- Resources to be deployed to your Web App -->
                  <resources>
                     <resource>
                        <!-- Where your artifacts are stored -->
                        <directory>${project.basedir}/target</directory>
                        <!-- Relative path to /site/wwwroot/ -->
                        <targetPath>/</targetPath>
                        <includes>
                           <include>app.jar</include>
                        </includes>
                     </resource>
                  </resources>
                  
                  <!-- Application Settings of your Web App -->
                  <appSettings>
                      <property>
                          <name>JAVA_OPTS</name>
                          <value>-Djava.security.egd=file:/dev/./urandom</value>
                      </property>
                  </appSettings>
               </configuration>
            </plugin>
            ...
         </plugins>
      </build>
   </project>
   ```   