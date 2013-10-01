The Virtual Sensor RDF Schema Editor generate a RDF description for single sensor nodes. The Schema Editor depends on the LD4Sensors Linked Data descriptions generator for sensor metadata and sensor observations. The LD4Sensor accepts input sent either manually by filling an online form or through a REST API.

The Schema editor is developed in JSF and deployed on JBOSS AS 7.1.1. The LD4Sensor server is a standalone server that runs the restlet framework (http://restlet.org/).

Currently the RDF schema editor is capable of generating new sensor instances based on the OpenIoT ontology. Work is underway to extend the editor to generate new sensors types by dynamically incorporating ontology extensions. 

* [[Virtual Sensor RDF Schema Editor Use|Use]]
* [[Virtual Sensor RDF Schema Editor Develop|Develop]]