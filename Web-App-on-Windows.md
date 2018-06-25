## Web App on Windows with Java 8, Tomcat and WAR deployment

The following configuration is applicable for below scenario:
- Referencing `<serverId>` in Maven's `settings.xml` to authenticate with Azure
- Web App on Windows
- Using Java 8 and Tomcat 8.5
- Using WAR to deploy **WAR** file to context path: `/${project.build.finalName}` in your Web App server
- Add Application Settings to your Web App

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

                  <!-- Java Runtime Stack for Web App on Windows-->
                  <javaVersion>1.8</javaVersion>
                  <javaWebContainer>tomcat 8.5</javaWebContainer>
                  
                  <!-- WAR deployment -->
                  <deploymentType>war</deploymentType>

                  <!-- Specify the war file location, optional if the war file location is: ${project.build.directory}/${project.build.finalName}.war -->
                  <warFile>custom/absolute/path/deploy.war</warFile>

                  <!-- Specify context path, optional if you want to deploy to ROOT -->
                  <path>/${project.build.finalName}</path>
                  
                  <!-- Application Settings of your Web App -->
                  <appSettings>
                     <property>
                        <name>your-setting-key</name>
                        <value>your-setting-value</value>
                     </property>
                  </appSettings>
               </configuration>
            </plugin>
            ...
         </plugins>
      </build>
   </project>
   ```