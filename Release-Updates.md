## Release 0.6.1 (v0.1.1 -> v0.6.1)

#### New modules:

* [Mobile-Sensors-Management](https://github.com/OpenIotOrg/openiot/wiki/Mobile-Sensors-Management) development and integration into the platform. 
   * [QoS manager](https://github.com/OpenIotOrg/openiot/wiki/QoS-Manager)
   * [CUPUS](https://github.com/OpenIotOrg/openiot/wiki/CUPUS)
* [Security module](https://github.com/OpenIotOrg/openiot/wiki/Security-Use-Console) development (CAS) and integration into the platform.   
* [Schema Editor & LD4S](https://github.com/OpenIotOrg/openiot/wiki/Virtual-Sensor-RDF-Schema-Editor) redesign development and integration into the platform for handling sensor types . 

#### Enhancements & bug-fixes:
* Updated OpenIoT ontology
    * Updated sensor type structure and converted it from string to URL
* Added “feature of interest” support to LSM-Light and X-GSN so that a User will be able to bind third party data with the sensor.
* Added ability at X-GSN to support RDF format sensor metadata at configuration time.
* All of the modules running within JBoss (except the security module) adopted a “[global properties](https://github.com/OpenIotOrg/openiot/wiki/Openiot-Commons-Library#properties)” file that resides at the JBoss instance to ease configuration and deployment of the platform.
* Hardcoded properties and various properties used within every project in various modules are now set in the [global properties](https://github.com/OpenIotOrg/openiot/wiki/Openiot-Commons-Library#properties) file.
* Updated the ui.core module so as to define the ui plug-ins at the global properties file.
* Sensor type support in LSM-Light.
* New LSM-client integration, that supports sensor types in several modules like X-GSN, Scheduler and SD&UM.
* LSM-Light with security support provided as a service from DERI premises currently for testing purposes.
* Support of LSM-Light to the cloud (tested in Amazon cloud).
* Added Maven support to all OpenIoT modules. 
* Added Maven parent project support for centralized control of the building/install process. This solves issue [#5](https://github.com/OpenIotOrg/openiot/issues/5).
* Packaging of the complete OpenIoT platform (for use and development) to an [Oracle Virtual Box for distribution](https://github.com/OpenIotOrg/openiot/wiki/Downloads#version-061).

#### Other Bug Fixes:
* XGSN publish to LSM reads from lsm-config instead of sensor metadata file. This solves issue [#49](https://github.com/OpenIotOrg/openiot/issues/49).
* SecurityIntegration: security management web-app uses hard-coded security server url. This solves issue [#74](https://github.com/OpenIotOrg/openiot/issues/74).
* Bug loading the filed names XGSN can't push data. This solves issue [#78](https://github.com/OpenIotOrg/openiot/issues/78).
* LSM-XGSN: can't push data  (requirement for sensor type update identification in LSM-Client). This solves issue [#80](https://github.com/OpenIotOrg/openiot/issues/80).