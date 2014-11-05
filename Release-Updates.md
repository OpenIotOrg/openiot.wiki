## Release 0.6.1 (v0.1.1 -> v0.6.1)

#### New modules:

* [Mobile-Sensors-Management](https://github.com/OpenIotOrg/openiot/wiki/Mobile-Sensors-Management) development and integration into the platform. 
   * [QoS manager](https://github.com/OpenIotOrg/openiot/wiki/QoS-Manager)
   * [CUPUS](https://github.com/OpenIotOrg/openiot/wiki/CUPUS)
* Security module development (CAS) and integration into the platform. https://github.com/OpenIotOrg/openiot/wiki/Security-Use-Console  
–	Schema Editor & LD4S redesign development and integration into the platform for handling sensor types (https://github.com/OpenIotOrg/openiot/wiki/Virtual-Sensor-RDF-Schema-Editor ). 

#### Enhancements & bug-fixes:
–	Updated OpenIoT ontology
•	Updated sensor type structure and converted it from string to URL
–	Added “feature of interest” support to LSM-Light and X-GSN so that a User will be able to bind third party data with the sensor.
–	Added ability at X-GSN to support RDF format sensor metadata at configuration time.
–	All of the modules running within JBoss (except the security module) adopted a “global properties” file that resides at the JBoss instance to ease configuration and deployment of the platform (https://github.com/OpenIotOrg/openiot/wiki/Openiot-Commons-Library#properties ).
–	Hardcoded properties and various properties used within every project in various modules are now set in the global properties file (https://github.com/OpenIotOrg/openiot/wiki/Openiot-Commons-Library#properties ).
–	Updated the ui.core module so as to define the ui plug-ins at the global properties file.
–	Sensor type support in LSM-Light.
–	New LSM-client integration, that supports sensor types in several modules like X-GSN, Scheduler and SD&UM.
–	LSM-Light with security support provided as a service from DERI premises currently for testing purposes.
–	Support of LSM-Light to the cloud (tested in Amazon cloud).
–	Added Maven support to all OpenIoT modules. 
–	Moreover added Maven parent project support for centralized control of the building/install process (https://github.com/OpenIotOrg/openiot/issues/5).
–	Packaging of the complete OpenIoT platform (for use and development) to an Oracle Virtual Box for distribution (https://github.com/OpenIotOrg/openiot/wiki/Downloads#version-061 ).

#### Other Bug Fixes:
–	XGSN publish to LSM reads from lsm-config instead of sensor metadata file #49 (https://github.com/OpenIotOrg/openiot/issues/49)
–	SecurityIntegration: security management web-app uses hardcoded security server url #74 (https://github.com/OpenIotOrg/openiot/issues/74 )
–	Bug loading the filed names XGSN can't push data #78 (https://github.com/OpenIotOrg/openiot/issues/78 )
–	LSM-XGSN: can't push data #80 (requirement for sensor type update identification in LSM-Client) (https://github.com/OpenIotOrg/openiot/issues/80 )