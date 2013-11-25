Since OpenIoT will be offered as open source project it is important that its various components use common libraries, platforms and development tools where applicable. This way it will be easier for the advanced users and developers to get involved and to move from one OpenIoT module to another without having to develop new skills to get involved. The main open source libraries, platform and development tools are listed below:

* Software project management tool:
    * [Apache Maven](http://maven.apache.org/) . It can manage a project's build, reporting and documentation from a central piece of information (pom XML file). It will be used in the OpenIoT code as a library and build management tool.

* Development environment:
   * [Eclipse IDE](http://www.eclipse.org/) . It is one of the most popular open source Integrated Development Environments and will be used as the main development environment in the OpenIoT project. 

* Web-Service implementation:
   * [RESTEasy](http://www.jboss.org/resteasy)  : is a JBoss project that provides various frameworks to help you build RESTful Web Services and RESTful Java applications. It is a fully certified and portable implementation of the JAX-RS specification. JAX-RS is a new JCP specification that provides a Java API for RESTful Web Services over the HTTP protocol.

* User interfaces: Some options for implementing the OpenIoT user interfaces are listed below:
   * Web Clients:
      * [JavaServer Faces](http://www.oracle.com/technetwork/java/javaee/javaserverfaces-139869.html) (JSF) : JavaServer Faces technology establishes the standard for building server-side user interfaces. With the contributions of the expert group, the JavaServer Faces APIs are being designed so that they can be leveraged by tools that will make web application development even easier.

      * [PrimeFaces](http://www.primefaces.org/) : Prime Technology is not a software vendor but a software development house along with the consulting and training activities. A framework that is not even used by its own creators can easily miss vital points regarding usability and simplicity. A major difference compared to vendor products is that we use PrimeFaces in all of our clients' projects as the front end framework. This helps us to view the project from an application developer's point of view so that we can easily realize the missing features and quickly fix the bugs. This significantly distinguishes PrimeFaces from other libraries.

      * [jsPlumb](https://github.com/sporritt/jsplumb/) : provides means for a developer to visually connect elements on their web pages. It uses SVG or Canvas in modern browsers and VML on IE 8 and below.

* Platform Management & Monitoring: 
   * Java Management Extensions (JMX). The JMX technology provides tools for building distributed, Web-based, modular and dynamic solutions for managing and monitoring devices, applications and service-driven networks. The JMX technology could be used to monitor and manage different OpenIoT modules from the OpenIoT Configuration/Monitor console. 
   * [JavaMelody](http://code.google.com/p/javamelody/) : The goal of JavaMelody is to monitor Java or Java EE application servers in quality assurance and production environments.

* Enterprise Application Platform. OpenIoT, at this point, will use the JBoss Application platform to serve as an Enterprise Server container to host the various OpenIoT modules.
   * [JBoss Application Platform](http://www.redhat.com/products/jbossenterprisemiddleware/application-platform/) . The JBoss Application Platform was created with the cloud in mind. It is based on a services-driven set of components and is running OSGi and the Java EE application server side by side.  

* RDF Database. OpenIoT will use LSM as the RDF store which uses the commercial version of Virtuoso and will also support the following Open Source database:  
   * [Sesame](http://www.openrdf.org/) . Framework for querying and analysing RDF data. This includes parsing, storing, inferring and querying of/over such data. It offers an easy-to-use API that can be connected to all leading RDF storage solutions.
   * [Virtuoso Open Source](http://www.openlinksw.com/dataspace/doc/dav/wiki/Main/).

* Testing Framework.
   * [JUnit](https://github.com/junit-team/junit) : is a unit testing framework for the Java programming language.

* SPARQL Client.
   * [Sesame](http://www.openrdf.org/)  : For accessing SPARQL interfaces Sesame client is used. 

* Logging.
   * [Logback](http://logback.qos.ch/)  : Logback is intended as a successor to the popular log4j project, picking up where log4j leaves off. Logback's architecture is sufficiently generic so as to apply under different circumstances. At present time, logback is divided into three modules, logback-core, logback-classic and logback-access.
