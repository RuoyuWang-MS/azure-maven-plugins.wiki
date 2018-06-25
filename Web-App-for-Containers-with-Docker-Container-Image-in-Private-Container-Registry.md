The following configuration is applicable for below scenario:
- Referencing `<serverId>` in Maven's `settings.xml` to authenticate with Azure
- Web App for Containers
- Using image `example.azurecr.io/image-name:latest` from private container registry `https://example.azurecr.io` as runtime stack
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
                  
                  <!-- Runtime Stack specified by Docker container image -->
                  <containerSettings>
                     <!-- Image name should include the private registry URL -->
                     <imageName>example.azurecr.io/image-name:latest</imageName>
                     <!-- Referencing serverId from settings.xml to authenticate with your private container registry -->
                     <serverId>private-registry-auth</serverId>
                     <!-- Private registry URL should include protocol HTTP or HTTPS -->
                     <registryUrl>https://example.azurecr.io</registryUrl>
                  </containerSettings>
                  
                  <!-- Application Settings of your Web App -->
                  <appSettings>
                     <property>
                        <name>PORT</name>
                        <value>8080</value>
                     </property>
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
> Note: Here is a [example](https://stackoverflow.com/a/39924695/6756246) about how to set up docker authentication in Maven settings.