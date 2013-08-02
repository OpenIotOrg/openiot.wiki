We use OAuth2.0 enabled CAS server (version 3.5.2) for authentication and authorization. It has been configured to persist data in a MySQL server using `MySQL5InnoDBDialect` hibernate dialect. It has also been configured to perform username/password based authentication against a **USERS** table in MySQL.

In order to modify the configuration of CAS, we use *Maven2 war overlay method*. This means that the files that we modify will replace the corresponding files in the standard CAS server war.


## Configuring JBoss
Here we assume that JBoss AS7 is used in standalone mode. By `$jboss-home` we refer to JBoss AS7 directory.

### Enabling SSL in JBoss
1. mkdir YOUR_SSL_DIR; cd YOUR_SSL_DIR
2. keytool -genkey -alias jbosskey -keypass changeit -keyalg RSA -keystore server.keystore (use "localhost" as Common Name [as answer to "What is your first and last name?"])
3. keytool -export -alias jbosskey -keypass changeit -file server.crt -keystore server.keystore
4. keytool -import -alias jbosscert -keypass changeit -file server.crt -keystore server.keystore (ignore the warning!)
5. In `$jboss-home/standalone/standalone.xml` add the following connector in <subsystem xmlns="urn:jboss:domain:web:1.1" ..
```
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


### Adding MySQL Data Source
This [article][AS7DS] explains how to configure a data source in JBoss AS 7. We first install MySQL JDBC driver as a module and then define the DataSource.

1. Create directory structure `$jboss-home/modules/com/mysql/main`.
2. Download and copy MySQL JDBC driver (in our case `mysql-connector-java-5.1.25-bin.jar`) to the _main_ directory created above.
3. Create a `module.xml` file with the following content (modify the driver's *jar* name according to the version you have copied in the _main_ directory):
```
<?xml version="1.0" encoding="UTF-8"?>

<!--
  ~ JBoss, Home of Professional Open Source.
  ~ Copyright 2010, Red Hat, Inc., and individual contributors
  ~ as indicated by the @author tags. See the copyright.txt file in the
  ~ distribution for a full listing of individual contributors.
  ~
  ~ This is free software; you can redistribute it and/or modify it
  ~ under the terms of the GNU Lesser General Public License as
  ~ published by the Free Software Foundation; either version 2.1 of
  ~ the License, or (at your option) any later version.
  ~
  ~ This software is distributed in the hope that it will be useful,
  ~ but WITHOUT ANY WARRANTY; without even the implied warranty of
  ~ MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
  ~ Lesser General Public License for more details.
  ~
  ~ You should have received a copy of the GNU Lesser General Public
  ~ License along with this software; if not, write to the Free
  ~ Software Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA
  ~ 02110-1301 USA, or see the FSF site: http://www.fsf.org.
  -->

<module xmlns="urn:jboss:module:1.0" name="com.mysql">
  <resources>
    <resource-root path="mysql-connector-java-5.1.25-bin.jar"/>
  </resources>
  <dependencies>
    <module name="javax.api"/>
  </dependencies>
</module>
```

4. In `$jboss-home/standalone/configutation/standalone.xml` add the following to __<datasources>__ and __<drivers>__ in `<subsystem xmlns="urn:jboss:domain:datasources:1.0">`
``` 
<datasource jndi-name="java:jboss/datasources/MySqlDS" pool-name="MySqlDS" enabled="true">
	<connection-url>jdbc:mysql://localhost:3306/openiot</connection-url>
	<driver>com.mysql</driver>
	<transaction-isolation>TRANSACTION_READ_COMMITTED</transaction-isolation>
	<pool>
		<min-pool-size>10</min-pool-size>
		<max-pool-size>100</max-pool-size>
		<prefill>true</prefill>
	</pool>
	<security>
		<user-name>openiot</user-name>
		<password>openiot_pass</password>
	</security>
	<statement>
		<prepared-statement-cache-size>32</prepared-statement-cache-size>
		<share-prepared-statements>true</share-prepared-statements>
	</statement>
</datasource>
```
```
<driver name="com.mysql" module="com.mysql">
	<xa-datasource-class>com.mysql.jdbc.jdbc2.optional.MysqlXADataSource</xa-datasource-class>
</driver>
```

## CAS Server

### Configuration
1. Copy `log4j.xml` from _resources_ directory to an external system directory and adjust the `log4j.config.location` property in _cas.properties_ file.
2. If you need to change the default CAS server address ( _https://localhost:8443_ ), you can change the `server.name` property in _cas.properties_ file.
3. For more information on configuring CAS server, please refer to the [official documents][CAS-DOCS].

### Creating the OpenIoT Database in MySQL
The OpenIoT database for authentication and authorization can be created using the SQL script located in _resources_ directory. We assume that user _openiot_ with password _openiot_pass_ exists and is granted all the necessary access rights to the _openiot_ database. If you define another username/password make sure that you modify the DataSource defined in JBoss. This script creates some default users, roles, permissions, and services. The most important user is the __admin__ user (with password _secret_) who can manage services in CAS. The following services exist in `RegisteredServiceImpl` table:

- **ServiceManager:** 
 This service is required for service management in CAS. The hostname and port in the _serviceId_ column can be changed if required.
- **HTTP:**
 This service is required for OAuth2.0 support in CAS. The hostname and port in the _serviceId_ column can be changed if required.
- **testkey1:**
 This is a test service for the purpose of demonstration. We will explain how to manage these services later in this documentation.


### Deployment
For deploying OpenIoT CAS server war in JBoss, use `mvn jboss-as:deploy`. Other goals of the jboss-as maven pluging are _redeploy_, _undeploy_, [etc][JBOSS-AS-MAVEN].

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