## System requirements
LSM-LIGHT server requires Java JDK 1.7. In order to setup LSM-LIGHT modules, there are some several required components need to be installed on your local system.
## Virtuoso Server
Virtuoso Universal Server is a middleware and database engine hybrid that combines the functionality of a traditional RDBMS, ORDBMS, virtual database, RDF, XML, free-text, web application server and file server functionality in a single system. For OpenIoT, we use the open source edition (VOS stable/version 7) of Virtuoso Universal Server (it is also known as OpenLink Virtuoso).
If you want to install a virtuoso server instance in your local server, please follow the instructions available at: https://github.com/openlink/virtuoso-opensource/tree/stable/7

Instructions on installing a virtuoso server on a ubunutu instance is available from [[InstallingVirtuosoOpensource7Ubuntu]]

## Apache Tomcat server
For the server side of LSM-LIGHT, we use Java Servlets, which are implemented on a Tomcat server. Please visit “http://tomcat.apache.org/” to download and install the latest Tomcat server version.

## Download
Source code can be cloned using GIT from OpenIoT’s repository on GitHub at the following address:
https://github.com/OpenIotOrg/openiot.git
The LSM-LIGHT module can be found under modules/lsm-light.
## Deploy from source code
LSM-LIGHT relies on Maven or its deployment. If you have not yet done so, you must Configure Maven before testing deployment.
LSM-LIGHT is deployed on Tomcat web server, thus, once Maven is successfully installed, you can deploy maven based LSM-LIGHT to Tomcat by using Maven-Tomcat plugin following the directions provided below. A non-maven solution is provided in User-Deployment section.
The steps to deploy LSM-LIGHT server side are the following:
1. Tomcat Authentication:
First, add a user with administrator access rights for Tomcat. For doing so, please edit this file – _“%TOMCAT_PATH%/conf/tomcat-users.xml“_.

File: tomcat-users.xml
```
   <?xml version='1.0' encoding='utf-8'?>
      '<tomcat-users'>   
      <role rolename="manager"/>   
      <role rolename="admin"/>   
      <user username="admin" password="password" roles="admin,manager"/> 
   </tomcat-users>
```
You will use the user “admin” to do the deployment.

2. Maven Authentication:
On Maven side, you need to add the same user authentication information in “%MAVEN_PATH%/conf/settings.xml“.

File: settings.xml

```
//... 
<server> 	
    <id>TomcatServer</id> 	
    <username>admin</username> 	
    <password>password</password> 
</server> 
//...
```
3. Maven-Tomcat-Plugin:
Declare “Maven-Tomcat plugin” and related Tomcat server detail in your pom.xml file.
```
<plugin> 	
	<groupId>org.codehaus.mojo</groupId> 	
	<artifactId>tomcat-maven-plugin</artifactId> 	
	<configuration> 		
		<url>http://127.0.0.1:8080/manager</url> 			
		<server>TomcatServer</server> 		
		<path>/lsm-light.server</path> 	
	</configuration> 
</plugin>
```
4. Deploy to Tomcat:
Issue “mvn tomcat:deploy” to package your project in a WAR file, and deploy it to the Tomcat server. To verify it, just access to the Tomcat’s manager page and make sure “/lsm-light.server” path exists.

URL : http://127.0.0.1:8080/manager/ or http://localhost:8080/manager/
 
## Triple storage server connection property file
In order to deploy LSM-LIGHT server side, please provide all initial parameters in the LSM server connection properties file (src/main/resource/ lsm_DBConnector_config.properties). The connection pool class will read all the configuration values from this file to connect to your triple storage server.  

```
Property Name	                                   Description	                       Example value

connection.driver_class	                       Java JDBC class name	           virtuoso.jdbc4.Driver

connection.url	                                   Server host	             jdbc:virtuoso://localhost:1111/

connection.username	                        Username connection	                    dba

connection.password	                        Password connection	                    dba

minConnection	                           Minimum number of connection	                     5

maxConnection	                           Maximum number of connection	                     10

acquireRetryAttempts	After attempting to acquire a connection and failing, try to connect these many times before giving up.
	                                                                                      5
```

## LSM Sensors Manipulation
These examples below illustrate some functionalities of LSM api (lsm-light.client module). By following this, the users will know how to communicate with LSM server (lsm-light.server module) and publish their sensor data into it.

**Example 1 - How to add a new sensor into the LSM triple store**

```
import java.util.Date;

import org.openiot.lsm.beans.Place;
import org.openiot.lsm.beans.Sensor;
import org.openiot.lsm.beans.User;
import org.openiot.lsm.http.LSMTripleStore;
import org.openiot.lsm.utils.ObsConstant;

public class TestLSM {

        /**
         * @param args
         */
        public static void main(String[] args) {
                // TODO Auto-generated method stub              
        
        try{  
         /*
          * add new sensor to lsm store. For example: Air quality sensor from Lausanne
          * Sensor name: lausanne_1057         
          */
                
         // 1. Create an instance of Sensor class and set the sensor metadata
         Sensor sensor  = new Sensor();
         sensor.setName("lausanne_1057");
         sensor.setAuthor("sofiane");
         sensor.setSourceType("lausanne");
         sensor.setInfor("Air Quality Sensors from Lausanne");
         sensor.setMetaGraph(“http://lsm.deri.ie/OpenIoT/demo/sensormeta#”);
         sensor.setDataGraph(“http://lsm.deri.ie/OpenIoT/demo/sensordata#”);  sensor.setSource("http://opensensedata.epfl.ch:22002/gsn?REQUEST=113&name=lausanne_1057");
         sensor.setTimes(new Date());
                 

	//set observed properties of sensor
	sensor.addProperty(ObsConstant.TEMPERATURE);
	sensor.addProperty(ObsConstant.HUMIDITY);

        // set sensor location information (latitude, longitude, city, country, continent...)
         Place place = new Place();
         place.setLat(46.529838);
         place.setLng(6.596818);
         sensor.setPlace(place);
         
         /*
          * Set sensor's author
          * If you don't have LSM account, please visit LSM Home page (http://lsm.deri.ie) to sign up
          */
         User user = new User();
         user.setUsername("sofiane");
         user.setPass("sofiane");
         sensor.setUser(user);
         
         // create LSMTripleStore instance
         LSMTripleStore lsmStore = new LSMTripleStore();
         
         //set user information for authentication
         lsmStore.setUser(user);
         
         //call sensorAdd method
         lsmStore.sensorAdd(sensor);
         
        }catch (Exception ex) {  
                ex.printStackTrace();
            System.out.println("cannot send the data to server");                                          
        }  
    }
}
```
**Example 2 - How to update sensor data within the LSM triple store**
```
        /*
         * An Observation is a Situation in which a Sensing method has been used to estimate or 
         * calculate a value of a Property of a FeatureOfInterest.
         */
        
        //create an Observation object
        Observation obs = new Observation();
        obs.setDataGraph(“http://lsm.deri.ie/OpenIoT/demo/sensordata#”);
        obs.setMetaGraph(“http://lsm.deri.ie/OpenIoT/demo/sensormeta#);
        // set SensorURL of observation
        //for example: "http://lsm.deri.ie/resource/8a82919d3264f4ac013264f4e14501c0" is the sensorURL of lausanne_1057 sensor
        obs.setSensor("http://lsm.deri.ie/resource/8a82919d3264f4ac013264f4e14501c0");
        //set time when the observation was observed. In this example, the time is current local time.
        obs.setTimes(new Date());
        /*
         * Relation linking an Observation to the Property that was observed
         */
        ObservedProperty obvTem = new ObservedProperty();
	obvTem.setObservationId(obs.getId());
	obvTem.setPropertyType(ObsConstant.TEMPERATURE);
	obvTem.setValue(9.58485958485958);
	obvTem.setUnit("C");
	obs.addReading(obvTem);
	
	ObservedProperty obvCO = new ObservedProperty();
	obvCO.setObservationId(obs.getId());
	obvCO.setPropertyType(ObsConstant.HUMIDITY);
	obvCO.setValue(0.0366300366300366);
	obvCO.setUnit("C");
	obs.addReading(obvCO);
	obs.setDataGraph("http://lsm.deri.ie/OpenIoT/new/sensordata#");
	obs.setMetaGraph("http://lsm.deri.ie/OpenIoT/new/sensormeta#");
        
        lsmStore.sensorDataUpdate(obs);
```
If the sensor metadata or sensor data are already in N-Triple format, you can use these methods sensorAdd(String triples) and sensorDataUpdate(String triples) to insert directly data into LSM triple store.

**Example 3 - Retrieve sensor object by sensorURL id or by sensor source**
```
       /*
        * the sensorURL id and sensor source are unique
        */
       Sensor sensor1 = lsmStore.getSensorById(http://lsm.deri.ie/resource/8a82919d3264f4ac013264f4e14501c0,”http://lsm.deri.ie/OpenIoT/demo/sensormeta#”);
       Sensor sensor2 = lsmStore.getSensorBySource(http://opensensedata.epfl.ch:22002/gsn?REQUEST=113&name=lausanne_1057, ,”http://lsm.deri.ie/OpenIoT/demo/sensormeta#”);
```
**Example 4 - Delete sensor data**
```
        /**
        * remove sensor 
        * @param sensorURL
        */
    lsmStore.sensorDelete("http://lsm.deri.ie/resource/8a82919d3264f4ac013264f4e14501c0",”http://lsm.deri.ie/OpenIoT/demo/sensormeta#”);

        /**
        * delete all reading data of specific sensor 
        * @param sensorURL
        */         
    lsmStore.deleteAllReadings("http://lsm.deri.ie/resource/8a82919d3264f4ac013264f4e14501c0");

         /**
          * delete sensor data at a certain period of time
         * @param sensorURL
         * @param dateOperator
         * @param fromTime
         * @param toTime
         * fromDate, toDate are java Date objects
         */
         Date fromDate = new Date();
         lsmStore.deleteAllReadings("http://lsm.deri.ie/resource/8a82919d3264f4ac013264f4e14501c0", "<=", fromDate, null);
      
         lsmStore.deleteAllReadings("http://lsm.deri.ie/resource/8a82919d3264f4ac013264f4e14501c0", null, fromDate, toDate);
```