## System Requirements
The Application Monitoring Module is part of the Core IDE module and supports any modern web browser (Chrome, Firefox, Safari, Opera, Internet Explorer > IE8).

## Deployment/Undeployment
By deploying the IDE Core module, the integrated Application Monitoring Module is also deployed.
### JBoss AS 6.0
**Deploy:** To deploy the Core IDE on JBoss AS 6.0, copy the `ide.core.war` to the server's `deploy` directory.

**Undeploy:** Remove the app war `ide.core.war` from the JBoss deploy directory while the server is running.
### JBoss AS 7.0
**Deploy**: To deploy the Core IDE on JBoss AS 7.0, copy the `ide.core.war` to the server's `standalone/deployments` directory.

**Undeploy**: To undeploy the application, you need to remove the `.deployed` marker file that is generated upon successful deployment of the Core IDE module.

