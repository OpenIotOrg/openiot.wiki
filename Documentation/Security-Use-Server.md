We have apdapted an OAuth2.0 enabled CAS server (version 3.5.2) for authentication and authorization in OpenIoT. It has been configured to store its data in a LSM-Light server.

In order to modify the configuration of CAS, we use *Maven2 war overlay method*. This means that the files that we modify will replace the corresponding files in the standard CAS server war.

The _security-server_ module depends on _utils.commons_ and _lsm-light.client_ components. Therefore, it is mandatory to install these components before trying to deploy the security-server module.

**Note:** In the context of security module, we use the term **service** to refer to any component that uses the OpenIoT security module for authentication and authorization. For example, in this context, LSM-light.server, SD&UM, Scheduler, and X-GSN are services. Here, the terms **service** and **client** are used interchangeably.

## Configuring JBoss
Here we assume that JBoss AS7 is used in standalone mode. By `$jboss-home` we refer to JBoss AS7 directory.

### Enabling SSL in JBoss
Assume that you store the required SSL files in a path YOUR_SSL_DIR_PATH (e.g., $jboss-home/standalone/configuration/ssl).

1. If the directory structure does not exist, run `mkdir -p YOUR_SSL_DIR_PATH`
2. Run `cd YOUR_SSL_DIR_PATH`
3. Run `keytool -genkey -alias jbosskey -keypass <password> -keyalg RSA -keystore server.keystore` 
Use "localhost" as Common Name [as answer to "What is your first and last name?"]. If you are deploying on a server, use the DNS name of the server instead of "localhost".
If you are deploying on a server with public IP (no DNS), use ip address as Common Name [as answer to "What is your first and last name?"]. Also add the following command to the keytool -genkey
`-ext san=ip:10.0.0.1'
4. Run `keytool -export -alias jbosskey -keypass <password> -file server.crt -keystore server.keystore`
5. Run `keytool -import -alias jbosscert -keypass <password> -file server.crt -keystore server.keystore` Ignore the warning!
6. In `$jboss-home/standalone/configuration/standalone.xml` add the following connector in <subsystem xmlns="urn:jboss:domain:web:1.1" ..

```XML
<connector name="https" protocol="HTTP/1.1" scheme="https" socket-binding="https" secure="true">
    <ssl name="https" key-alias="jbosskey" password=<password> certificate-key-file="YOUR_SSL_DIR_PATH/server.keystore" />
</connector>
```
7. Restart JBoss and go to https://localhost:8443 to see if SSL is enabled and works correctly.
8. Next, you'll have to import this certificate into the java trust-store with the command `keytool -import -keystore $JAVA_HOME/jre/lib/security/cacerts -file server.cert -alias incommon`. In Linux you will have to do this as root.

### JBOSS SSL Troubleshooting
```
If you encounter the error, unable to load the key (as documented by a bug report here https://issues.apache.org/bugzilla/show_bug.cgi?id=38217) follow the below steps

In step 3, 4, and 5 ensure the <password> parameter for keypass and the security store password (requested during command execution in the terminal) are identical.

To remove the previously registered key use the command
keytool -delete -noprompt -alias jbosskey -keystore server.keystore
```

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
  * _security.automaticServiceSetup:_ indicates whether or not the bootstrapping should be done if the data graph is empty. The default value is __true__.
  * _security.initialize.admin.username:_ username of the admin user. The default value is __admin__.
  * _security.initialize.admin.password:_ password of the admin user. The default value is __secret__.
  * _security.initialize.admin.email:_ email of the admin user. The default value is __admin@openiot.eu__.
  * _security.initialize.lsmserver.username:_ default username for LSM-light.server. The same property exists for _scheduler_ and _sdum_ modules.
  * _security.initialize.lsmserver.password:_ default password for LSM-light.server. The same property exists for _scheduler_ and _sdum_ modules.
  * _security.initialize.cas.prefix:_ the prefix for the CAS service. If you are not deploying on localhost, change the address (or port).
  * _security.initialize.management.prefix:_ the prefix for the security management console service. If you are not deploying on localhost, change the address (or port).
  * _security.initialize.management.key:_ the _key_ for the security management console service.
  * _security.initialize.management.secret:_ the _secret_ for the security management console service.
  * _security.demoWebappServices:_ the list of web application services that are created for each demo user (if enabled by setting _security.automaticServiceSetup_ to true) upon signing up.
  * _security.demoServices:_ the list of all demo services that are enabled for demo users if this feature is activated as mentioned above.

The following services are created in the bootstrapping step:

- **ServiceManager:** 
 This service is required for service management in CAS. The hostname and port in the _serviceId_ column can be changed if required.
- **HTTP:**
 This service is required for OAuth2.0 support in CAS. The hostname and port in the _serviceId_ column can be changed if required.
- **lsm-server:**
 This service is defined for the LSM Server.
- **openiot-security-manager-app:**
 This service corresponds to the management console of the security&privacy module.
We will explain how to manage these services later in this documentation.


### Deployment
For deploying OpenIoT CAS server war in JBoss, go to security-server module and run `mvn jboss-as:deploy`. If the deployment is successful, you must be able to see a web application called _openiot-cas_ deployed in JBoss. Go to <https://localhost:8443/openiot-cas> and log in using the default admin credentials to verify the deployment.

### Managing Services in OpenIoT CAS
Each client has to be registered in CAS in order to be recognized for OAuth2.0. The OpenIoT [security management console](Security-Use-Console#managing-services) provides a web interface for registering new services and managing the existing ones.


[SunCertPathBuilderException]: <http://www.mkyong.com/webservices/jax-ws/suncertpathbuilderexception-unable-to-find-valid-certification-path-to-requested-target>
[SSL-ISSUES]: <https://wiki.jasig.org/display/CASUM/SSL+Troubleshooting+and+Reference+Guide>
[AS7DS]: <https://community.jboss.org/wiki/DataSourceConfigurationInAS7>
[CAS-DOCS]: <https://wiki.jasig.org/display/CASUM/Home>
[JBOSS-AS-MAVEN]: <http://docs.jboss.org/jbossas/7/plugins/maven/latest/>