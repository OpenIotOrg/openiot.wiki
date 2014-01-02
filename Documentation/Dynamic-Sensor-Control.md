## Main Released Functionalities and Services
In the context of T5.2 Resource Sharing & Management, a Dynamic Sensor Control module has been developed in order to extend the X-GSN module’s functionality. The functionality of this module periodically queries the LSM-Light for the active sensors and activates/deactivates the relevant virtual sensors on the X-GSN module. In order to implement the module it was necessary to provide an extension to the API of X-GSN that would perform these queries that identify the currently active sensors. 

##Download, Deploy and Run
The current module is embedded in the X-GSN module, therefore the process to download, install and run this module is already handled when performing the same process with X-GSN. Refer to the [X-GSN section]([[X-GSN]])for specific details.

## Source Code Analysis
This section describes the architecture of the Dynamic Sensor Control code. Figure 30 represents the UML class diagram that facilitates the Sensor Use Identification functionality (identify the X-GSN sensors that are used in the queries, and activate/deactivate virtual-sensors accordingly).

### UML Diagram
The following UML depicts the classes comprised in the Dynamic Sensor Control Module. The Parser interface and the SensorParser implementation class are in charge of parsing the RDF metadata in LSM-Light, and extract the identifiers of the virtual sensors. The DynamicControlTask class encapsulates the operations of activation and de-activation of virtual sensors. It has a SparqlClient attached to be able to pose SPARQL queries, get results (which can be later parsed) and get the virtual sensor identifiers to activate or de-activate.


// UML

###Class Components
The following tables analyse various class methods of the module’s components.
<p align="center">**Parser**

|Service Name| Input          | Output      | Info|
|------------|----------------|-------------|-----------------------------------------------------------|
|parse       :|TupleQueryResult|Collection<T>|This method should be implemented by any class implementing the Parser<T> Interface|
// TABLE