We use OAuth2.0 enabled CAS server (version 3.5.2) for authentication and authorization. It has been configured to persist data in a LSM-Light server.

In order to modify the configuration of CAS, we use *Maven2 war overlay method*. This means that the files that we modify will replace the corresponding files in the standard CAS server war.

The _security-server_ module depends on _utils.commons_ and _lsm-light.client_ components. Therefore, it is mandatory to install these components before trying to deploy the security-server module.


## Configuring JBoss
Here we assume that JBoss AS7 is used in standalone mode. By `$jboss-home` we refer to JBoss AS7 directory.

### Enabling SSL in JBoss
1. mkdir YOUR_SSL_DIR; cd YOUR_SSL_DIR
2. keytool -genkey -alias jbosskey -keypass changeit -keyalg RSA -keystore server.keystore (use "localhost" as Common Name [as answer to "What is your first and last name?"])
3. keytool -export -alias jbosskey -keypass changeit -file server.crt -keystore server.keystore
4. keytool -import -alias jbosscert -keypass changeit -file server.crt -keystore server.keystore (ignore the warning!)
5. In `$jboss-home/standalone/standalone.xml` add the following connector in <subsystem xmlns="urn:jboss:domain:web:1.1" ..

```XML
<connector name="https" protocol="HTTP/1.1" scheme="https" socket-binding="https" secure="true">
    <ssl name="https" key-alias="jbosskey" password="changeit" certificate-key-file="YOUR_SSL_DIR/server.keystore" />
</connector>
```
6. Restart JBoss and go to https://localhost:8443 to see if it works.

### SSL Troubleshooting
If you encounter the following error, follow the steps suggested [here][SunCertPathBuilderException].

```
SunCertPathBuilderException: Unable To Find Valid Certification Path To Requested Target
```
Also you might find the solution for your ssl-related issues [here][SSL-ISSUES].

## CAS Server

### Configuration
1. Copy `security-server/src/main/webapp/WEB-INF/cas.properties` to `$jboss-home/standalone/configuration/`. In case you don't want to use the predefined path for _cas.properties_, you can set your desired path in `security-server/src/main/webapp/WEB-INF/sprint-configuration/propertyFileConfigurer.xml`.
  * If you need to change the default CAS server address ( _https://localhost:8443_ ), you can change the __server.name__ property in _cas.properties_ file.
  * The lifetime of tickets can be configured by two properties: 1) __tgt.maxTimeToLiveInSeconds__ that specifies the maximum time to live of the ticket. After this amount of time, the ticket will expire no matter how many times it has been accessed; 2) __tgt.timeToKillInSeconds__ that determines the the maximum time during which the ticket can remain idle. If no accesses occur after this period, the ticket will expire.
  * For more information on configuring CAS server, please refer to the [official documents][CAS-DOCS].
2. Copy `security-server/resources/logback-cas.xml` to `$jboss-home/standalone/configuration/`. In case you want to use a different path, you can change the predefined one in your _cas.properties_ file.
  * In this file, you can configure logging properties including log file names and log levels.
3. Update _security.lsm.sparql.endpoint_ and _security.lsm.graphURL_ properties in your _openiot.properties_ file ([OpenIoT Commons & Properties](Openiot-Commons-Library)).

### Exporting initial data into LSM
In order to initialize LSM graph for security module, the following steps need to be followed:
- Create the graph that you have configured for _security.lsm.graphURL_ property in your LSM instance, if it does not exist.
- Since this step is performed standalone, we need to have _openiot.properties_ file in classpath. Copy your   _openiot.properties_ file to `security-server/target/classes`.
- Run `mvn exec:java` in security-server module.

After successfully doing the above steps, some default users, roles, permissions, and services are created in the specified LSM graph. The most important user is the __admin__ user (with password _secret_) who can manage services in CAS. The following services are pre-defined:

- **ServiceManager:** 
 This service is required for service management in CAS. The hostname and port in the _serviceId_ column can be changed if required.
- **HTTP:**
 This service is required for OAuth2.0 support in CAS. The hostname and port in the _serviceId_ column can be changed if required.
- **testservice1:**
 This is a test service for the purpose of demonstration.
- **testservice2:**
 This is a test service for the purpose of demonstration.
- **openiot-security-manager-app:**
 This service corresponds to the management console of the security&privacy module.
We will explain how to manage these services later in this documentation.


### Deployment
For deploying OpenIoT CAS server war in JBoss, use `mvn jboss-as:deploy`. Other goals of the jboss-as maven pluging are _redeploy_, _undeploy_, [etc][JBOSS-AS-MAVEN]. If the deployment is successful, you must be able to see a web application called _openiot-cas_ deployed in JBoss. Go to <https://localhost:8443/openiot-cas> and log in using the default admin credentials to verify the deployment.

### Managing Services in CAS
Each client has to be registered in CAS in order to be recognized for OAuth2.0. To Add a new client follow these steps:

1. Go to <https://localhost:8443/openiot-cas/services/manage.html>
2. Provide your username and password if you are redirected to the login form. Only users with role _ROLE_ADMIN_ can access service manager. This can be configured through `userDetailsService` bean in _deployerConfigContext.xml_ and `cas.securityContext.serviceProperties.adminRoles` property in _cas.properties_ file.
3. In the __Manage Services__ page, click on __Add New Service__.
4. In the __Name__ field enter the _clientId_ of the client.
5. In the __Service URL__ field enter the callback URL of the client. In case of using __buji-pac4j__ client library, it is something similar to `http://localhost:9080/callback?client_name=CasOAuthWrapperClient`.
6. In the __Description__ field enter the secret of the client.
7. In the __Theme Name__ field enter the name of the client to be shown to the user in access confirmation page.

[SunCertPathBuilderException]: <http://www.mkyong.com/webservices/jax-ws/suncertpathbuilderexception-unable-to-find-valid-certification-path-to-requested-target>
[SSL-ISSUES]: <https://wiki.jasig.org/display/CASUM/SSL+Troubleshooting+and+Reference+Guide>
[AS7DS]: <https://community.jboss.org/wiki/DataSourceConfigurationInAS7>
[CAS-DOCS]: <https://wiki.jasig.org/display/CASUM/Home>
[JBOSS-AS-MAVEN]: <http://docs.jboss.org/jbossas/7/plugins/maven/latest/>