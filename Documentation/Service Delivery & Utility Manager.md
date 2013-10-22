* [[Use|SD&UM-Use]]
* [[Develop|SD&UM-Develop]]


The Service Delivery & Utility Manager (see Figure Below) has (as its name indicates) a dual functionality. On the one hand (as a service manager), it is the module enabling data retrieval from the selected sensors comprising the OpenIoT service. On the other hand, the utility manager maintains and retrieves information structures regarding service usage and supports metering, charging and resource management processes. So the role of the SD&UM is to provide means for:
* Executing and delivering the requested services,
* Accessing and processing data streams from the cloud,
* Taking into account processing instructions specified during the request formulation,
* Keeping track of utility parameters associated with the service, for example:
  * Time  the service is used,
  * Volume of data transmitted,
  * Number and type of sensors used,
* Managing and maintaining utility data records.
* Implementing accounting and billing schemes based on the utility data records.

![OpenIoT Architecture](Documentation/images/ArchitectureHighLevelWithoutSteps191112.jpg)

## Supported Services 
Service Delivery & Utility Manager supports the following functionalities: 
* **Subscribe for a report**: This service enables the user to invoke an already defined service from the “ServiceDescription” entity (Figure below). And by providing a destination address (URI) will instantiate a mechanism of delivering reports to the designated URI in the predefined user’s interval ( provided by the user at the “QueryControls” instance) by invoking the SD&UM’s Callback Service.
* **Callback service**: This service is instantiated by the “Subscribe for a report” service and invoked based on the schedule defined by the user at the service registration time. If the query is executed normally, the callback service invokes the callback results service.
  * **Callback results**: By invoking the callback results the SD&UM will attempt to deliver results to the subscriber application.
Get the subscribers for a service: This service enables the user to retrieve the list of applications (URIs) subscribed to a specific service.
* **Unsubscribe for a report**: This service is invoked by the user and deactivates the “Subscribe for a report” service.
* **Poll for a report**: This service enables the user to invoke an already defined service from the “serviceDescription” entity only once. The service invocation will produce a single result set. In case the query executes normally, the “Poll for a report” service invokes the callback results service.
* **Get the utility usage of a user**: This service enables the user to retrieve the utility usage which involves a specific user. By providing the user’s ID the “Get the utility usage of a user” service retrieves the related services of the specific user from the “serviceDescription” entity. It then collects the usage history from the “utilityUsageHistory” entity and by using special utility usage algorithms and in relation with the policies applied for the provided services it returns the overall usage/cost of the platform for the selected user.
* **Get the utility usage of a registered service**: This service enables the user to retrieve the utility usage related to a registered service. By providing the “serviceID” it collects the usage history from the “utilityUsageHistory” entity and by employing special utility usage algorithms, combined with the charging policies specified for the provided services it returns the usage/cost of the platform for the selected service.
* **Record utility usage of a service**: This service is invoked from the “Callback service” and upon its invocation the volume of the requested data and the type of resources used are stored to the “utilityUsageHistory” entity for later use from the “Get the utility usage of a registered service” and the “Get the utility usage of a user” services.
* **Get service status**: This service enables the user to retrieve the status of a specific service by providing the service ID. The registered service status service shall check the “serviceStatus” entity and send all the available information to the user.
* **Get service**: This service is used to get the description of a registered service. This information is retrieved by accessing the “serviceDescription” entity.
* **Get the available services identification**: This service provides the ability to a user to collect a list of registered services related with a specific user. These service IDs, names and descriptions are available from the “serviceDescription” entity.
* **Get user**: This service is used by the OpenIoT platform’s access control mechanisms so as to retrieve a user’s information, access rights and restrictions in order to implement data filtering and access rights.
* **Get the available services**: This service provides the ability to a user to collect all the defined requests/services of a specific user.

Note that to be able to invoke the “Subscribe for a report”, “Unsubscribe for a report”, “Poll for a report”, “Get the Subscribers for a Service”, “Get the Utility Usage of a User”, “Get Service”, “Get User”, “Get the available services” and “Get the available Services identification” services the user must first get logged-in to the system by authenticating with his/her ID. Moreover, the results provided to the user are prior filtered based on his/her account restrictions and the resources which are accessible based on his/her profile. The account restrictions data are provided by the “user” and the “accessControl” entities. 

![Main OpenIoT Modules and Entities](Documentation/images/Architecture_DataAndRelationsWithoutStoringFormat210113.jpg)


## API Specifications

The current release of the OpenIoT Service Delivery & Utility Manager implements the functionalities/capabilities that are reflected in the interface listed below.

List of primitives comprising the OpenIoT SD&UM implemented API:

```
<<interface>>
SDUManagerInterface
---
pollForReport (applicationID: String): SdumServiceResultSet
getApplication(applicationID: String): OAMO
getService (serviceID: String): OSMO
getAvailableAppIDs (userID: String): DescriptiveIDs
getAvailableServiceIDs (applicationID: String): DescriptiveIDs
getUser (userID: String): OpenIotUser
```

The services description as long as their inputs and outputs are listed in the Table below. 

Service Delivery & Utility Manager implemented API definition

|Service Name|	Input|	Output |	Info|
|-------|----------|----------|-----------|
|pollForReport	|String serviceID	|SdumServiceResultSet |Invokes a previously defined Service having the specified applicationID. This call will produce only one Result Set.|
|getService	|String serviceID	|OSMO	|Used to retrieve the description (OSMO) of an available service. Requires as input a Service ID.|
|getApplication	|String applicationID	|OAMO	|Used to retrieve the description (OAMO) of an available Application. Requires as input an Application ID.|
|getAvailableAppIDs	|String userID	|DescriptiveIDs	|Used to retrieve the available applications (a list of applicationID/ServiceName/ServiceDescription triplet) already registered by a specific user. Requires as input a User ID.|
|getAvailableServiceIDs	|String serviceID	|DescriptiveIDs	|Used to retrieve the available services (a list of serviceID/ServiceName/ServiceDescription triplet) already registered by a specific user. Requires as input a Service ID.|
|getUser	|String userID	|OpenIotUser	|Used to retrieve the user’s information for implementing access control mechanisms.|

### Objects


The Schemata as long as the schema diagrams of SdumServiceResultSet, OAMO, OSMO and DescriptiveID can be found in “APPENDIX I – SCHEMATA” section below.





