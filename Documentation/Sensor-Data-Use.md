## System requirements
LSM-LIGHT.client requires Java JDK 1.6 or later version. However, we recommend using Java JDK 1.7.
## Libraries requirements
* Dom4j (download here: http://sourceforge.net/projects/dom4j/) 
* Jena (download here: http://jena.apache.org/download/index.html)
## Download
LSM-LIGHT.client can be downloaded as Java JAR from the LSM Home page or OpenIoT binary distribution repository: https://github.com/OpenIotOrg/openiot/tree/develop/utils/lib 

## Deployment

### LSM-LIGHT server side deployment
 When LSM-LIGHT maven project is correctly deployed (exported to a war file), if you already have your Tomcat server running and the server cannot be stopped, please follow this procedure to deploy LSM-LIGHT without any interruption to your server:
1. Change to the root directory of your web application. In this case the root directory would be TOMCAT_HOME/webapps/onjava/.
2. Copy the lsm-light.server WAR file, lsm-light.server.war, to the TOMCAT_HOME/webapps directory.
If you're deploying this WAR file to the Tomcat installation that you were developing in, then you will need to back up your development directory and remove it from the TOMCAT_HOME/webapps directory.
3. Go to Tomcat Manager web page and refresh it.
### LSM-LIGHT client side deployment
#### Export lsm-light.client source code to jar file by Maven
1. Open a command line interface and navigate to the root directory of the scheduler Project.
For example: (/Git3/modules/lsm-light/lsm-light.client)
2. Install using maven (in Command Prompt or from Eclipse or other IDE) to build the lsm-light.client.jar file of LSM-LIGHT.client source code. 
* For command prompt:
                 ** mvn clean package install**
(for example: XXX@ubuntu:~/Git3/modules/lsm-light/lsm-light.client$ mvn clean package install )

The lsm-light.jar file is generated in the target folder inside our ‘modules’ folder. For example: (/Git3/modules/lsm-light/lsm-light.client/target/lsm-light.client-0.0.1.jar).

**Alternative: Install using maven from Eclipse**

1. Import Existing maven project File>Import>Maven>Existing Maven Projects
2. Click the “Browse” button and navigate to the commons’s source code directory that has been previously downloaded.
3. Choose the lsm-light.client and click the Finish button.
4. Right click on the lsm-light.client project and choose Run As>Maven Install
Now you are ready to use this library from the Other OpenIoT modules.

The LSM API is used by the Scheduler, SDUM and X-GSN. In order to communicate with your LSM server side, please attach the LSM API into your project’s library and follow the examples mentioned in Developer-Manual section (3.3.2.1) to insert and retrieve OpenIoT data from LSM server.  