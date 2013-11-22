OpenIoT Architecture is comprised by seven main elements. Figure below illustrates these elements which are listed below:


<p align="center">
[<align="center"><img src="Documentation/images/ArchitectureHighLevelWithoutSteps191112.jpg" width="500">](Documentation/images/ArchitectureHighLevelWithoutSteps191112.jpg)



* The **Sensor Middleware** (Extended Global Sensor Network, X-GSN) collects filters and combines data streams from virtual sensors or physical devices. It acts as a hub between the OpenIoT platform and the physical world.  The Sensor Middleware is deployed on the basis of one or more distributed instances (nodes), which may belong to different administrative entities. The prototype implementation of the OpenIoT platform will use the GSN sensor middleware which will be extended and now called X-GSN (Extended GSN). 

* The **Cloud Data Storage** (Linked Sensor Middleware, **LSM**) enables the storage of data streams stemming from the sensor middleware thereby acting as a cloud database. The cloud infrastructure stores also a metadata required for the operation of the OpenIoT platforms (functional data). In addition to data streams and metadata, the cloud could also host computational (software) components of the OpenIoT platform (i.e. Schedules and SD&UM) in order to benefit from the elasticity, scalability and performance characteristics of the cloud.

* The **Scheduler** processes all the requests for on-demand deployment of services and ensures their proper access to the resources (e.g. data streams) that they require. This component undertakes the following tasks: it discovers the sensors and the associated data streams that can contribute to service setup, it manages a service and selects/enables the resources involved in service provision.

* The **Service Delivery & Utility Manager** performs a dual role. On the one hand, it combines the data streams as indicated by service workflows within the OpenIoT system in order to deliver the requested service (with the help of the SPARQL query provided by the Scheduler). To this end, this component makes use of the service description and resources identified and reserved by the Scheduler component. On the other hand, this component acts as a service metering facility which keeps track of utility metrics for each individual service. This metering functionality will be accordingly used to drive functionalities such as accounting, billing and utility-driven resource optimization. Such functionalities are essential in the scope of a utility (pay-as-you-go) computing paradigm, such as the one promoted by OpenIoT.

* The **Request Definition** component enables on-the-fly specification of service requests to the OpenIoT platform. It comprises a set of services for specifying and formulating such requests, while also submitting them to the Global Scheduler. This component may be accompanied by a GUI (Graphical User Interface).

* The **Request Presentation** component, which is in charge of the visualization of the outputs of a service that is provided within the OpenIoT platform. This component selects mashups from an appropriate library in order to facilitate service presentation. It is expected that service integrators implementing/integrating solutions with the OpenIoT platform are likely to enhance or even override the functionality of this component on the basis of a GUI pertaining to their solution.

* The **Configuration and Monitoring** component, which enables management and configuration of functionalities over the sensors and the (OpenIoT) services that are deployed within the OpenIoT platform. It is also supported by a GUI.

The OpenIoT Architecture is an instantiation of the reference architecture of the European Research Cluster on the Internet of Things ([IERC](http://www.internet-of-things-research.eu/))