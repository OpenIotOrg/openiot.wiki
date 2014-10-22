## System requirements
All you need to run the Schema Editor is Java 7.0 (Java SDK 1.7), JBoss AS 7.1.X and a deployed version of OpenIoT LSM-Light and Security modules

## Prerequisite
LSM-Light (client and server)
OpenIoT CAS (Security Modules)

## Deployment/Undeployment
_JBoss AS 7.1.X_

_Deploy_: To deploy the Schema Editor on JBoss AS 7.X, copy the ui.schemaeditor.war to the server's standalone/deployments directory.
_Undeploy_: To undeploy the application, you need to remove the .deployed marker file that is generated upon successful deployment of the Schema Editor module.

You can find more detailed directions on deploying application on JBoss AS7 [here](https://docs.jboss.org/author/display/AS7/Application+deployment).

## Running the software
Please open the following link in your favourite web browser.
http://localhost:8080/ui.schemaeditor/

This will re-direct to the OpenIoT security module. If you are using the VDK, you can trial the Schema Editor using the credentials openiot/openiot.

For more help w.r.t OpenIoT CAS, please refer to [Security Module](https://github.com/OpenIotOrg/openiot/wiki/Security)

## Using the Schema Editor
The landing page is a navigator page for
* Sensor Type Editor
* Sensor Instance Editor

### Sensor Type Editor
The sensor type editor is used to create new sensor classes which will be automatically stored as an extension to the OpenIoT ontology in LSM server. Below is a screenshot of the sensor type editor with a sample sensor description

![](Documentation/images/schemaeditor/Editor1.png)

[Image1](Documentation/images/schemaeditor/Editor1.png)

[Image2](Documentation/images/schemaeditor/Editor2.png)