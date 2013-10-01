### Maven Dependencies
The first step in using the authentication & authorization client is to add the following dependencies to your pom file:
```
<dependency>
    <groupId>org.openiot</groupId>
    <artifactId>security.client</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
<dependency>
    <groupId>org.apache.shiro</groupId>
    <artifactId>shiro-web</artifactId>
    <version>1.2.2</version>
</dependency>
<dependency>
    <groupId>org.pac4j</groupId>
    <artifactId>pac4j-oauth</artifactId>
    <version>1.4.1-SNAPSHOT</version>
</dependency>
<dependency>
    <groupId>io.buji</groupId>
    <artifactId>buji-pac4j</artifactId>
    <version>1.2.0-SNAPSHOT</version>
</dependency>
```
We use Apache Shiro [Apache Shiro][SHIRO] for authentication & authorization. [buji-pac4j][buji-pac4j] adds support for OAuth2.0 (using [pac4j][pac4j] library) authentication to Apache Shiro.


### Shiro Webapp Configuration
In order to initialize Shiro in a web application, add the following XML chunk to your __web.xml__:
```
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
For configuring Shiro, we can create a file named __shiro.ini__ with the following example contents, taken from the [security webapp demo][DEMO], and place it into the classpath (e.g. in __WEB-INF__ directory):

```INI
[main]
#shiro.loginUrl = /login.jsp

casOauthClient=org.pac4j.oauth.client.CasOAuthWrapperClient
casOauthClient.casOAuthUrl=https://localhost:8443/openiot-cas/oauth2.0
casOauthClient.key=testkey1
casOauthClient.secret=testsecret1

# Sets the callbackUrl for each client in the list
clients = org.pac4j.core.client.Clients
clients.callbackUrl = http://localhost:9080/callback
clients.clientsList = $casOauthClient

clientsFilter = io.buji.pac4j.ClientFilter
clientsFilter.clients = $clients
clientsFilter.failureUrl = /error500.jsp

casOauthRoles = io.buji.pac4j.filter.ClientRolesAuthorizationFilter
casOauthRoles.client = $casOauthClient

casOauthUsers = io.buji.pac4j.filter.ClientUserFilter
casOauthUsers.client = $casOauthClient

clientsRealm = org.openiot.security.client.CasOAuthClientRealm
clientsRealm.permissionsURL = https://localhost:8443/openiot-cas/oauth2.0/permissions
clientsRealm.defaultRoles = ROLE_USER
clientsRealm.clients = $clients

cacheManager = org.apache.shiro.cache.MemoryConstrainedCacheManager
securityManager.cacheManager = $cacheManager

[urls]
# The /login.jsp is not restricted to authenticated users (otherwise no one could log in!), but
# the 'authc' filter must still be specified for it so it can process that url's
# login submissions. It is 'smart' enough to allow those requests through as specified by the
# shiro.loginUrl above.

/logout = logout
/callback = clientsFilter
/account/** = casOauthRoles[ROLE_USER]
/login.jsp = casOauthUsers
/** = anon
```

The line `shiro.loginUrl = /login.jsp` is commented since have configured Shiro to use OAuth authentication and the user will be redirected to the login page on our OAuth server.
`casOauthClient.casOAuthUrl` property specifies the address of the OAuth provider to which users will be redirected for authentication. 
`casOauthClient.key` designates the _clientID_ of the web client and `casOauthClient.secret` specifies its _secret_.
`clientsRealm.permissionsURL` is the URL on the OAuth provider for retrieving permissions of the authenticated user.

In the __[urls]__ section, we can define security rules using URL patterns. In the sample configuration file `/account/** = casOauthRoles[ROLE_USER]` indicates that for accessing all URLS under `/account/` the user must have _ROLE_USER_ which requires that the user be authenticated. `/** = anon` indicates that all other URLs can be accessed without the need for authentication. For more information on configuring Shiro please refere to its [official documents][SHIRO_DOCS].

### Manual Redirection
Using access control rules in the __[urls]__ section of Shiro configuration file, is the easiest way to handle access to different resources of the web application. However, this can also be performed manually, for example in a servlet.
The following code snippet in a servlet checks whether on not the user has already been authenticated. If not, it redirects the user to the login page (in our case, it redirects the user to the login page on the OAuth provider).

```
import org.apache.shiro.SecurityUtils;
import org.apache.shiro.subject.Subject;
import org.openiot.security.client.AccessControlUtil;
...
Subject subject = SecurityUtils.getSubject();
	if (!subject.isAuthenticated())
		AccessControlUtil.getInstance().redirectToLogin(req, resp);
```

### Checking for Permissions and Roles
Having made sure that the user has been authenticated, it is straightforward to check if the user has a role or permission using `org.openiot.security.client.AccessControlUtil` utility:

1. `AccessControlUtil.hasPermission(String perm)`: checks whether or not the user has the given permission
2. `AccessControlUtil.hasRole(String role)`: checks whether or not the user has the given role
3. `AccessControlUtil.getAuthorizationManager()`: returns a configured instance of `org.openiot.security.client.AuthorizationManager`. This class can be used to obtain more complex authorization information.

There are two main methods in `AuthorizationManager`:

1. `hasPermission(String permStr, OAuthorizationCredentials credentials)`: verifies if the user with provided credentials has the given permission or not
2. `hasRole(String role, OAuthorizationCredentials credentials)`: verifies if the user with provided credentials has the given role or not


`OAuthorizationCredentials` is a placeholder for credential information of a user or client. It contains the _accessToken_ of the user granted by OAuth provider, the _clientId_ of the client that is used by the user, and the credentials of the caller client. If client A uses a service on client B, then B is considers the caller. In other words, when B wants to check for authorization information of a user of client A, it has to provide to the OAuth server not only the credentials of the user and client A, but also its own credentials.

In order to learn more about how to use wildcard permissions please refer to Apache Shiro [documentation][Shiro-Permissions]. 

### Running the demo
1. Download and install the [security-server][security-server] and [security-client][security-client] modules from OpenIoT github repository.
2. Download the [security-webapp-demo][DEMO] module.
3. Start JBoss and if the security-server is not deployed yet, deploy it by using maven command `mvn jboss-as:deploy` in the root folder of security-server module.
4. If the security-client module is not installed yet, install it by issuing `mvn install` in its root folder.
4. In the root folder of the demo use `mvn exec:java` to run the web server that contains the demo webapp.
5. Go to [[http://localhost:9080]] to see the demo. If you see a security warning by the browser, ignore it and make the browser proceed.




[SHIRO]: <http://shiro.apache.org/>
[buji-pac4j]: <https://github.com/bujiio/buji-pac4j>
[pac4j]: <https://github.com/leleuj/pac4j>
[DEMO]: <https://github.com/OpenIotOrg/openiot/tree/epfl-develop/modules/security/security-webapp-demo>
[SHIRO_DOCS]: <http://shiro.apache.org/web.html>
[security-server]: <https://github.com/OpenIotOrg/openiot/tree/epfl-develop/modules/security/security-server>
[security-client]: <https://github.com/OpenIotOrg/openiot/tree/epfl-develop/modules/security/security-client>
[Shiro-Permissions]: <http://shiro.apache.org/permissions.html>