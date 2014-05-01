We use OAuth2.0 enabled CAS server (version 3.5.2) for authentication and authorization. It has been configured to persist data in a LSM-Light server.

In order to modify the configuration of CAS, we use *Maven2 war overlay method*. This means that the files that we modify will replace the corresponding files in the standard CAS server war.

The _security-server_ module depends on _utils.commons_ and _lsm-light.client_ components. Therefore, it is mandatory to install these components before trying to deploy the security-server module.


## Configuring JBoss
Here we assume that JBoss AS7 is used in standalone mode. By `$jboss-home` we refer to JBoss AS7 directory.

### Enabling SSL in JBoss
Assume that you store the required SSL files in a path YOUR_SSL_DIR_PATH (e.g., $jboss-home/standalone/configuration/ssl).

1. If the directory structure does not exist, run `mkdir -p YOUR_SSL_DIR_PATH`
2. Run `cd YOUR_SSL_DIR_PATH`
3. Run `keytool -genkey -alias jbosskey -keypass changeit -keyalg RSA -keystore server.keystore` 
Use "localhost" as Common Name [as answer to "What is your first and last name?"]. If you are deploying on a server, use the DNS name of the server instead of "localhost".
4. Run `keytool -export -alias jbosskey -keypass changeit -file server.crt -keystore server.keystore`
5. Run `keytool -import -alias jbosscert -keypass changeit -file server.crt -keystore server.keystore` Ignore the warning!
6. In `$jboss-home/standalone/configuration/standalone.xml` add the following connector in <subsystem xmlns="urn:jboss:domain:web:1.1" ..

```XML
<connector name="https" protocol="HTTP/1.1" scheme="https" socket-binding="https" secure="true">
    <ssl name="https" key-alias="jbosskey" password="changeit" certificate-key-file="YOUR_SSL_DIR_PATH/server.keystore" />
</connector>
```
6. Restart JBoss and go to https://localhost:8443 to see if SSL is enabled and works correctly.

### SSL Troubleshooting
If you encounter the following error, follow the steps suggested [here][SunCertPathBuilderException].

```
SunCertPathBuilderException: Unable To Find Valid Certification Path To Requested Target
```
Also you might find the solution for your ssl-related issues [here][SSL-ISSUES].

## CAS Server

### Configuration
Configuration parameters for security-server module (OpenIoT CAS) can be found in OpenIoT global properties file ([OpenIoT Commons & Properties](Openiot-Commons-Library)).

* _security.lsm.sparql.endpoint:_ the LSM SPARQL endpoint
* _security.lsm.graphURL:_ the graph in which data will be stored
* _server.name:_ the CAS server address
* The lifetime of tickets can be configured by two properties: 1) __tgt.maxTimeToLiveInSeconds__ that specifies the maximum time to live of the ticket. After this amount of time, the ticket will expire no matter how many times it has been accessed; 2) __tgt.timeToKillInSeconds__ that determines the the maximum time during which the ticket can remain idle. If no accesses occur after this period, the ticket will expire.
* _Parameters for exporting initial data into LSM:_ when the OpenIoT CAS server is deployed for the first time, if its data graph is empty, by default some bootstrapping data will be stored in the graph. This data includes the Administrators user information and its default roles and permissions, as well as the default services. The relevant properties are the following:
  * _security.lsm.initializeOnStartup:_ indicates whether or not the bootstrapping should be done if the data graph is empty. The default value is __true__.
  * _security.lsm.initialize.admin.username:_ username of the admin user. The default value is __admin__.
  * _security.lsm.initialize.admin.password:_ password of the admin user. The default value is __secret__.
  * _security.lsm.initialize.admin.email:_ email of the admin user. The default value is __admin@openiot.eu__.
  * _security.initialize.lsmserver.username:_ default username for LSM-light.server.
  * _security.initialize.lsmserver.password:_ default password for LSM-light.server.
  * _security.initialize.cas.prefix:_ the prefix for CAS services. If you are not deploying on localhost, change the address (or port).
  * _security.initialize.management.prefix:_ the prefix for security management console service. If you are not deploying on localhost, change the address (or port).

The following services are created in the bootstrapping step:

- **ServiceManager:** 
 This service is required for service management in CAS. The hostname and port in the _serviceId_ column can be changed if required.
- **HTTP:**
 This service is required for OAuth2.0 support in CAS. The hostname and port in the _serviceId_ column can be changed if required.
- **lsm-server**
 This service is defined for the LSM Server.
- **openiot-security-manager-app:**
 This service corresponds to the management console of the security&privacy module.
We will explain how to manage these services later in this documentation.


### Deployment
For deploying OpenIoT CAS server war in JBoss, go to security-server module and run `mvn jboss-as:deploy`. If the deployment is successful, you must be able to see a web application called _openiot-cas_ deployed in JBoss. Go to <https://localhost:8443/openiot-cas> and log in using the default admin credentials to verify the deployment.

### Managing Services in CAS
Each client has to be registered in CAS in order to be recognized for OAuth2.0. To Add a new client follow these steps:

1. Go to <https://localhost:8443/openiot-cas/services/manage.html>
2. Provide your username and password if you are redirected to the login form. Only users with role __ROLE_ADMIN__ can access service manager. This can be configured through `userDetailsService` bean in _deployerConfigContext.xml_ and `cas.securityContext.serviceProperties.adminRoles` property in _openiot.properties_ file.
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