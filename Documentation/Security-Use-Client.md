OpenIoT security client can be used in web applications that provide a user interface and interact directly with users. It can also be used in intermediate service providers that interact with other components through WebServices or REST calls. This modules provides authentication and access control utilities.

### Maven Dependencies
The first step in using the authentication & authorization client is to add the following dependencies to your pom file:
```XML
<dependency>
    <groupId>org.openiot</groupId>
    <artifactId>security.client</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
<dependency>
    <groupId>org.apache.shiro</groupId>
    <artifactId>shiro-web</artifactId>
    <version>1.2.2</version>
    <scope>compile</scope>
</dependency>
```
We use [Apache Shiro][SHIRO] for authentication & authorization. [buji-pac4j][buji-pac4j] adds support for OAuth2.0 (using [pac4j][pac4j] library) authentication to Apache Shiro.

## Usage for Web Applications
If you are developing a web application that directly interacts with users, you can use the utilities that are provided by the OpenIoT security client.

### Shiro Webapp Configuration
In order to initialize Shiro in a web application, add the following XML chunk to your __web.xml__:
```XML
<context-param>
    <param-name>shiroEnvironmentClass</param-name>
    <param-value>org.openiot.security.client.CustomIniWebEnvironment</param-value>
</context-param>
<context-param>
    <param-name>module-name</param-name>
    <param-value>MODULE_NAME</param-value>
</context-param>
<filter>
    <filter-name>ShiroFilter</filter-name>
    <filter-class>org.apache.shiro.web.servlet.ShiroFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>ShiroFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
<listener>
    <listener-class>org.apache.shiro.web.env.EnvironmentLoaderListener</listener-class>
</listener>
```
For configuring Shiro, we can create a file named __web-client.ini__ with the following example contents, taken from the [security management console][DEMO], and place it into the classpath (e.g. in __WEB-INF__ directory). A better option is to create a file named __web-client-MODULE_NAME.ini__ in the JBoss configuration folder. In fact, if this file is not found, the security client will try to find a  __web-client.ini__ file in the classpath of your module. **MODULE_NAME** should be replaced by the actual name you give to your module.

```INI
[main]
casOauthClient=org.pac4j.oauth.client.CasOAuthWrapperClient
casOauthClient.casOAuthUrl=https://localhost:8443/openiot-cas/oauth2.0
casOauthClient.key=openiot-security-manager-app
casOauthClient.secret=openiot-security-manager-app-secret

# Sets the callbackUrl for each client in the list
clients = org.pac4j.core.client.Clients
clients.callbackUrl = http://localhost:8080/security.management/callback
clients.clientsList = $casOauthClient

clientsFilter = org.openiot.security.client.CasOAuthClientFilter
clientsFilter.clients = $clients
clientsFilter.failureUrl = /error.xhtml

casOauthRoles = io.buji.pac4j.filter.ClientRolesAuthorizationFilter
casOauthRoles.client = $casOauthClient

casOauthUsers = io.buji.pac4j.filter.ClientUserFilter
casOauthUsers.client = $casOauthClient

clientsRealm = org.openiot.security.client.CasOAuthClientRealm
clientsRealm.permissionsURL = https://localhost:8443/openiot-cas/oauth2.0/permissions
clientsRealm.defaultRoles = ROLE_USER
clientsRealm.clients = $clients

# Using a shiro native session manager instead of the Servlet container's sessions
sessionManager = org.apache.shiro.web.session.mgt.DefaultWebSessionManager
# 1,800,000 milliseconds = 30 seconds
sessionManager.globalSessionTimeout=1800000
securityManager.sessionManager = $sessionManager

[roles]

[urls]

# NOTE: Order matters! The first match wins.

/logout = logout
/callback = clientsFilter
/signup.xhtml = anon
/error.xhtml = anon
/index.* = anon
/index = anon
/home.* = anon
/home = anon
/javax.faces.*/** = anon
/?*/** = casOauthRoles[ROLE_USER]
```

- `casOauthClient.casOAuthUrl` property specifies the address of the OAuth provider to which users will be redirected for authentication. 
- `casOauthClient.key` designates the _clientID_ of the web client and `casOauthClient.secret` specifies its _secret_. If you specify the properties `casOauthClient.MODULE_NAME.key` and `casOauthClient.MODULE_NAME.secret` in the global _openiot.properties_ file, you can skip providing `casOauthClient.key` and `casOauthClient.secret` in the ini file, otherwise they will be overridden by the values from the _openiot.properties_ file.
- `clients.callbackUrl` is the URL that is called back by CAS server. It consists of the URL of your application followed by `/callback`.
- `clientsRealm.permissionsURL` is the URL on the OAuth provider for retrieving permissions of the authenticated user. If the OpenIoT CAS is deployed in a different place, this URL must be updated accordingly.
- `sessionManager` must be set according to the above example ini config file. 

In the __[urls]__ section, we can define protection rules using URL patterns. In the sample configuration file, /signup.xhtml, /index.\*, /javax.faces.\*/\*\*, and /home.\* are configured to be accessible to users without requiring them to log in. /?\*/\*\* = casOauthRoles[ROLE_USER] signifies that all other resources are protected and are accessible only to authenticated users. If the user has not been logged in yet, he/she will be redirected to OpenIoT CAS login page.
/logout = logout and /callback = clientsFilter must be left as they are to provide logout capability and OAuth authentication.
For more information on configuring Shiro please refere to its [official documents][SHIRO_DOCS].

### Manual Redirection
Using access control rules in the __[urls]__ section of Shiro configuration file is the easiest way to handle access to different resources of the web application. However, this can also be performed manually, for example in a servlet.
The following code snippet in a servlet checks whether on not the user has already been authenticated. If not, it redirects the user to the login page (in our case, it redirects the user to the login page on the OpenIoT CAS).

```Java
import org.apache.shiro.SecurityUtils;
import org.apache.shiro.subject.Subject;
import org.openiot.security.client.AccessControlUtil;
...
Subject subject = SecurityUtils.getSubject();
	if (!subject.isAuthenticated())
		AccessControlUtil.getInstance().redirectToLogin(req, resp);
```

### Checking for Permissions and Roles
Having made sure that the user has been authenticated, it is straightforward to check if the user has a role or permission for the given service (e.g., current web application) using `org.openiot.security.client.AccessControlUtil` utility class:

1. `hasPermission(String perm)`: checks whether or not the user has the given permission
2. `hasRole(String role)`: checks whether or not the user has the given role

In order to use the utility methods provided by `AccessControlUtil` first we need to obtain a reference to its (singleton) object using `AccessControlUtil.getInstance()` method. Then you can call the desired methods on this reference as shown in the following example:

```Java
...
for (RegisteredService registeredService : services) {
    String name = registeredService.getName();
		
    // Checking access
    if (AccessControlUtil.getInstance().hasPermission("admin:user_mgmt:" + name))
        allServices.put(registeredService.getId(), registeredService);
    }
...
```

`AccessControlUtil.getInstance().getOAuthorizationCredentials()` returns an instance of `OAuthorizationCredentials` that contains _userId_ of the authenticated user, _accessToken_ of the user, and _clientId_ of the web application. 

### Tag libraries
A set of JSP and JSF tag libraries are provided to facilitate using authentication and authorization in OpenIoT applications. We explain how to use JSF taglib here. Using JSP taglib is similar.

In order to be able to use JSF taglib in an XHTML page, we need declare openiot namespace by adding `xmlns:openiot="http://openiot.org/tags"` to the _html_ tag:

```XML
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:ui="http://java.sun.com/jsf/facelets" xmlns:h="http://java.sun.com/jsf/html" xmlns:p="http://primefaces.org/ui"
xmlns:f="http://java.sun.com/jsf/core" xmlns:openiot="http://openiot.org/tags">
```

The available tags are as the following:
- __\<openiot:hasPermission name="PERM\_NAME">__ renders the tag body if the user has the permission specified by PERM\_NAME
- __\<openiot:lacksPermission name="PERM\_NAME">__ does not render the tag body if the user lacks the permission specified by PERM\_NAME
- __\<openiot:hasRole name="ROLE\_NAME">__ renders the tag body if the user has the role specified by ROLE\_NAME
- __\<openiot:laksRole name="ROLE\_NAME">__ does not render the tag body if the user lacks the role specified by ROLE\_NAME
- __\<openiot:hasAnyRoles name="ROLE\_NAME1, ROLE\_NAME2, ...">__ renders the tag body if the user has at least one of the roles specified by ROLE\_NAME1, ROLE\_NAME2, etc.


Security-client module also provides JSF tags for Apache Shiro ([shiro-faces][Shiro-faces]). In order to use these tags in your XHML document, declare Shiro's namespace in your documents by adding `xmlns:shiro="http://shiro.apache.org/tags"` to the _html_ tag. The following tags can be used in your JSF pages (other tags are not recommended to be used):
- __\<shiro:user>__ renders the tag body if the user is authenticated
- __\<shiro:guest>__ renders the tag body if the user is not authenticated
- __\<shiro:principal type="org.pac4j.oauth.profile.casoauthwrapper.CasOAuthWrapperProfile" property="id"/>__ displays the username of the user

### Sample Web Applications using Security&Privacy module
The OpenIoT security management console uses security-client module for authentication and authorization.
It is a good example of how to use this module in your application. Information regarding how to install the management console can be found [here](Security-Use-Console).

Moreover, we have provided a simple web application demo which demonstrates some of the functionality of the OpenIoT security and privacy module. To install this demo, follow the instructions below:

1. Download and install the [security-server][security-server] and [security-client][security-client] modules and their dependencies from OpenIoT github repository.
2. Download the [security-webapp-demo][DEMO] module.
3. Start JBoss and if the security-server is not deployed yet, deploy it by using maven command `mvn jboss-as:deploy` in the root folder of security-server module.
4. If the security-client module is not installed yet, install it by issuing `mvn install` in its root folder.
4. In the root folder of the demo use `mvn exec:java` to run the web server that contains the demo webapp.
5. Go to [[http://localhost:9080]] to see the demo. If you see a security warning by the browser, ignore it and make the browser proceed.

## RESTful Usage
### Configuration
In order to use the security client, first obtain an instance of `org.openiot.security.client.AccessControlUtil` configured for RESTful authentication and authorization, by calling `AccessControlUtil.getRestInstance("module-name")` or `AccessControlUtil.getRestInstance()`. "module-name" is the name of the module that is using the security client. 
If the second method is called for obtaining ans instance of the `AccessControlUtil` class then you must create a file `rest-client.ini` in the classpath, with the content similar to the following example:

```INI
[main]

casOauthClient=org.openiot.security.client.rest.CasOAuthWrapperClientRest
casOauthClient.casOAuthUrl=https://localhost:8443/openiot-cas/oauth2.0
casOauthClient.casOAuthRestUrl=https://localhost:8443/openiot-cas/openiot1/tickets
casOauthClient.key=testservice1
casOauthClient.secret=testsecret1

# Sets the callbackUrl for each client in the list
clients = org.pac4j.core.client.Clients
clients.callbackUrl = http://localhost:8080/sth/callback
clients.clientsList = $casOauthClient

clientsRealm = org.openiot.security.client.rest.CasOAuthClientRealmRest
clientsRealm.permissionsURL = https://localhost:8443/openiot-cas/oauth2.0/permissions
clientsRealm.defaultRoles = ROLE_USER
clientsRealm.clients = $clients
```

- `casOauthClient.casOAuthRestUrl` property specifies the address of the OAuth provider for RESTful authentication. 
- `casOauthClient.key` designates the _clientID_ of the client and `casOauthClient.secret` specifies its _secret_.
- `clients.callbackUrl` can be always left as it is, since it is not used
- `clientsRealm.permissionsURL` is the URL on the OAuth provider for retrieving permissions of the authenticated user. If the OpenIoT CAS is deployed in a different place, this URL must be updated accordingly.

If the first method that takes the name of your module is used to obtain an instance of the `AccessControlUtil` class then you can provide the key and secret of your client in the global openiot.properties file as follows:

- casOauthClient.key.MODULE_NAME=CLIENT_KEY
- casOauthClient.secret.MODULE_NAME=CLIENT_SECRET

Replace __MODULE_NAME__ with the name of your module (the same as the parameter given to `getRestInstance` method). CLIENT_KEY and CLIENT_SECRET should also be replaced by the key and secret of your client.

If a file named `rest-client-MODULE_NAME.ini` is found in the JBoss configuration folder, it is read by security client module as the configuration file, otherwise a `rest-client.ini` must be placed in the classpath of your module with the content similar to the example above. If the key and secret are found for your module in the global openiot.properties file, they are used. Otherwise the security client expects to find the key and secret configured in the ini file as the above example shows.

### SSL Troubleshooting
If the security-server (openiot-cas) is deployed on a host other than the localhost and the server has a self-signed certificate, you might get the following error:

```
javax.net.ssl.SSLPeerUnverifiedException: peer not authenticated
```

In this case you need to add the server's certificate to the list of trusted certificates of the JVM. One way of doing that is by performing the following steps:

* echo -n | openssl s_client -connect SERVER_ADDRESS:8443 | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > SERVER_ADDRESS.cert
* keytool -importcert -alias "SERVER_ADDRESS" -file SERVER_ADDRESS.cert -keystore JRE_PATH/lib/security/jssecacerts

Replace SERVER_ADDRESS with the address of the server and JRE_PATH with the path of the your jre. If _jssecacerts_ does not exist, use _cacerts_ instead.

### Authentication and Authorization
Having obtained , for example in `restInstance`, an instance of `org.openiot.security.client.AccessControlUtil` configured for RESTful authentication and authorization, the following functionality is accessible.

* For logging in and obtaining a token, use `restInstance.login()` method and provide your username and password.
* Use `restInstance.getOAuthorizationCredentials()` to obtain an _OAuthorizationCredentials_ object containing the token, clientId, userId, and the full resource URI of userId.
* For logging out and destroying the token, use `restInstance.logout()`.

Having made sure that your application has been authenticated, it is straightforward to check if a user has a role or permission for your application or another service.

Assume that your OpenIoT application (e.g., SD&UM) is called A and has the clientId __serviceA__ and token __tokenA__. A web application (e.g., Request-Presentation) called C with clientId __serviceC__ requests one of your services on behalf of user U. User U has been authenticated. Token __tokenU__ has been assigned to C (because in a web application, the token is given to the application instead of the user). For fulfilling the C's request you need to check if U is permitted to access the requested resource(s) on your application. You can write a similar code as the following:

```Java
String permissionString = ...
AccessControlUtil instance = AccessControlUtil.getRestInstance();
OAuthorizationCredentials callerCredentials = new OAuthorizationCredentials(tokenU, serviceC, null);
OAuthorizationCredentials credentials = new OAuthorizationCredentials(tokenA, serviceA, callerCredentials);
if(instance.hasPermission(permissionString, credentials)){
    // Proceed with fulfilling the request
} else {
    // Deny fulfilling the request
}
```

Now, assume that C is requesting a service from an OpenIoT service provider B (e.g., LSM), having clientId __serviceB__ and token __tokenB__. For fulfilling this request, B needs to use a service from your application. For fulfilling the B's request you need to check if U is permitted to access the requested resource(s) on your application. You can write a similar code as the following:

```Java
String permissionString = ...
AccessControlUtil instance = AccessControlUtil.getRestInstance();
OAuthorizationCredentials userCredentials = new OAuthorizationCredentials(tokenU, serviceC, null);
OAuthorizationCredentials callerCredentials = new OAuthorizationCredentials(tokenB, serviceB, userCredentials);
OAuthorizationCredentials credentials = new OAuthorizationCredentials(tokenA, serviceA, callerCredentials);
if(instance.hasPermission(permissionString, credentials)){
    // Proceed with fulfilling the request
} else {
    // Deny fulfilling the request
}
```

#### Notes
* The same procedure can be used for testing if a user has a specific role, using `AccessControlUtil.hasRole(..)` methods.
* _OAuthorizationCredentials_ allows more than two callers to be chained, but this must be avoided. if the chain contains two credentials (including our credential), the second credentials is used as user's credentials. If the chain contains three credentials (including our credential), the third credentials is used as user's credentials. If the chain contains more than three credentials, the rest are ignored.
* In cases where you need to check if a user is authorized to access some resources on another OpenIoT service rather than your application, there are variants of the above methods that take a __targetClientId__ parameter. Your application is allowed to do this only if it has the necessary permission on the target OpenIoT service provider denoted by _targetClientId_. By default this permission is called __"ext:retrieve_permissions"__.

### Sample Restful usage
lsm-light.server uses the restful authentication and authorization provided by the security client module for verifying if the incoming requests have the sufficient permissions to be fulfilled. lsm-light.server has a rest-client.ini file in the classpath, but the key and secret can be overridden by defining *casOauthClient.key.lsm-server* and *casOauthClient.secret.lsm-server* properties in the global openiot.properties file. lsm-light.server uses the [SecurityUtil][SecurityUtil] class for checking permissions.

## Cache Configuration
In order to reduce the traffic between your application and the OpenIoT CAS, the security client can cache the authorization information it retrieves from OpenIoT CAS. In order to activate caching you need to add the following in the Shiro configuration file (either _shiro.ini_ or _rest-client.ini_).

```INI
cacheManager = org.apache.shiro.cache.ehcache.EhCacheManager
cacheManager.cacheManagerConfigFile=classpath:ehcache-sec-client.xml
securityManager.cacheManager = $cacheManager
```

We use [Ehcache] cache provider and `cacheManager.cacheManagerConfigFile` specifies the configuration file. For example in the above configuration, Shiro will look for a file named __ehcache-sec-client.xml__ in the classpath. A sample configuration file can be found in `security-client/src/test/resources`. Instead of _classpath:_ prefix you can use _url:_, _file:_ or simply provide a valid path to the config file without any prefix. In Ehcache config file you can change the default values in `defaultCache` element. Particularly, tune _timeToIdleSeconds_ and _timeToLiveSeconds_ parameters.

Great attention must be given to using caching, otherwise you might allow permissions to users while their tokens have been expired or they don't have those permissions anymore. You can clean the whole cache by calling `AccessControlUtil.getAuthorizationManager().clearCache(null)`. The authorization information for the current user can be removed from the cache by calling `AccessControlUtil.reset()`.

## Token Expiry
Since tokens are represented only by a string, the only way to find out if a token has been expired is to contact the OpenIoT CAS by calling `hasPermission()` or `hasRole()` and check for an exception of type `AccessTokenExpiredException`. Since this exception is a _runtime_ exception, you don't need to surround every call to `hasPermission()` or `hasRole()` methods by _try-catch_ blocks. In a web application you can instruct your container to forward the user to a specific page when this exception occurs. `AccessTokenExpiredException.getToken()` returns the token that has been expired.

The above approach is not reliable if we enable caching. _AccessControlUtil_ provides the method `getExpiredAccessToken(OAuthorizationCredentials credentials)` to achieve this goal. This method returns the first expired token in _credentials_, if there is any. Otherwise, it returns _null_.



[SHIRO]: <http://shiro.apache.org/>
[buji-pac4j]: <https://github.com/bujiio/buji-pac4j>
[pac4j]: <https://github.com/leleuj/pac4j>
[DEMO]: <https://github.com/OpenIotOrg/openiot/tree/epfl-develop/modules/security/security-management>
[SHIRO_DOCS]: <http://shiro.apache.org/web.html>
[security-server]: <https://github.com/OpenIotOrg/openiot/tree/epfl-develop/modules/security/security-server>
[security-client]: <https://github.com/OpenIotOrg/openiot/tree/epfl-develop/modules/security/security-client>
[Shiro-Permissions]: <http://shiro.apache.org/permissions.html>
[Shiro-faces]: <http://deluan.github.io/shiro-faces/>
[Ehcache]: <http://ehcache.org>
[SecurityUtil]: <https://github.com/OpenIotOrg/openiot/blob/security-integration/modules/lsm-light/lsm-light.server/src/main/java/org/openiot/lsm/utils/SecurityUtil.java>