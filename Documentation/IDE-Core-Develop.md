## System Requirements
The requirements for this project is Java 7.0 (Java SDK 1.7) or higher, Maven 3.0 or higher. The application this project produces is designed to be run on JBoss Enterprise Application Platform 6 or JBoss AS 7.1. 

## Deployment/Undeployment
To download the IDE source code, use your favourite git client and pull the code from one of the following links:
* HTTPS: https://github.com/OpenIotOrg/openiot.git
* SSH: git@github.com:OpenIotOrg/openiot.git
The Core IDE module is available under the “openiot/ui/ide/ide.core/” folder

### JBoss AS 6.0
Deploy: To deploy the scheduler on JBoss AS 6.0, copy the `ide.core.war` to the server's `deploy` directory.

Undeploy: Remove the app war `scheduler.core.war` from the JBoss deploy directory while the server is running.
### JBoss AS 7.0
**Deploy**: To deploy the scheduler on JBoss AS 7.0, copy the `ide.core.war` to the server's `standalone/deployments` directory.

**Undeploy**: To undeploy the application, you need to remove the `.deployed` marker file that is generated upon successful deployment of the scheduler module.