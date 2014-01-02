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
|------------|----------------|-------------|---------------------------------------------|
|parse       |TupleQueryResult|Collection<T>|This method should be implemented by any class implementing the Parser<T> Interface|


The **Parser **interface is part of the Strategy Design Pattern that is used to manage various Parser subclasses that are used from the SparqlClient. Each class implementing this interface returns a Collection of the type defined at runtime.

<p align="center">**ParserFactory**

|Service Name| Input          | Output      | Info|
|------------|----------------|-------------|---------------------------------------------|
|SENSOR_PARSER|void|SensorParser|Sensor parser implements the Parser<String> interface meaning that the parse method returns a Collection of Strings|

**ParserFactory** implements a Static Factory Design pattern that creates objects that implement the   `Parser<T>` interface. 

<p align="center">**SensorParser**

|Service Name| Input          | Output      | Info|
|------------|----------------|-------------|---------------------------------------------|
|parse|TupleQueryResult|Collection<String>|Simply calls the parseTQR method|
|parseTQR|TupleQueryResult|Collection<String>|Implementation of the actual parsing functionality|

SensorParser implements a `Parser<String>` interface and is the only concrete implementation at the moment. Sensor parser parses TupleQueryResults and returns Strings that represent a sensor ID. The parser is executed over the SPARQL query results from LSM-Light.


<p align="center">**DynamicControlTask (Singleton)**

|Service Name| Input          | Output      | Info|
|------------|----------------|-------------|---------------------------------------------|
|run|void|void|This is the main method of the class that is executed once a timer starts it|
|activateSensor|File|void|Copies active sensors from the LSM-Light directory to the virtual-sensors directory|
|deactivateSensor|File|void|Deletes inactive sensors from the virtual-sensors directory|
|getGSNSensors|String|Map<String, File>|Retrieves GSN sensors from the specified path|
|loadSparqlClient|void|SparqlClient|Initializes the sparql client|
|getInstance|void| |Retrieves the singleton instance|

**DynamicControlTask** is the class providing the main dynamic sensor control functionality. Since it is desirable that only a single task of that type is running at a given time, it is implemented as a singleton. Other than that its’ main responsibilities are using the SparqlClient class to query the LSM-Light for active sensors and activate/deactivate the corresponding virtual sensors. The activateSensor and deactivateSensor method implements the copy and activation of sensors, if they are announced in LSM-Light. Conversely, the deactivate Sensor deletes inactive sensors in X-GSN, thus optimizing the use of resources in the system.

<p align="center">**DynamicControlTask (Singleton)**

|Service Name| Input          | Output      | Info|
|------------|----------------|-------------|---------------------------------------------|
|run|void|void|This is the main method of the class that is executed once a timer starts it|
|activateSensor|File|void|Copies active sensors from the LSM-Light directory to the virtual-sensors directory|
|deactivateSensor|File|void|Deletes inactive sensors from the virtual-sensors directory|
|getGSNSensors|String|Map<String, File>|Retrieves GSN sensors from the specified path|
|loadSparqlClient|void|SparqlClient|Initializes the sparql client|
|getInstance|void| |Retrieves the singleton instance|
