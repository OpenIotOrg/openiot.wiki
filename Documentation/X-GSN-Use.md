# System requirements
X-GSN requires Java JDK 1.6 to run. If you have a higher version of Java, there is no problem as the binary version of X-GSN is already compiled against the right version.

# Running GSN
X-GSN can be controlled from the command line with the commands provided hereafter:

```
gsn-start	Starts the X-GSN server
gsn-stop	Stops the X-GSN server
lsm-register	Registers sensor metadata to LSM
```
The X-GSN web server will be running and listening on default port 22001. You can see it running by browsing the page at: http://localhost:22001

# Semantic annotation of sensor data
## Configuring GSN for integration with LSM
In order to connect GSN with LSM, you need to edit the file **conf/lsm_config.properties**. There, you need to specify user credentials and LSM schema to use. See following sample:

    username=user
    password=pass
    metaGraph=http://lsm.deri.ie/OpenIoT/demo/sensormeta#
    dataGraph=http://lsm.deri.ie/OpenIoT/demo/sensordata#

## Creating virtual sensor metadata
In order to associate metadata with a virtual sensor, you need to create a metadata file that will be associated with the virtual sensor. The metadata file has to be located in the same folder as the virtual sensor and needs to have the same name as the virtual sensor name appended with the extension **(.metadata)**. For example, a virtual sensor named _sensor1.xml_ will have an associated metadata file named _sensor1.xml.metadata_. Sample virtual sensors with associated metadata can be found in **(virtual-sensors/samples/LSM)**.

### Sample metadata file
    sensorName=opensense_1
    dataGraph=http://lsm.deri.ie/OpenIoT/demo/sensordata#
    metaGraph=http://lsm.deri.ie/OpenIoT/demo/sensormeta#
    source=http://planetdata.epfl.ch:22002/gsn?REQUEST=113&name=opensense_1
    author=opensense
    sensorType=lausanne
    sourceType=lausanne
    information=Air Quality Sensors from Lausanne station 1
    sensorID=http://lsm.deri.ie/resource/1150805994572850
    registered=true
    fields=humidity,temperature
    field.humidity.propertyName=Humidity
    field.humidity.unit=Percent
    field.temperature.propertyName=Temperature
    field.temperature.unit=C

## Registering sensors to LSM

Sensors can be registered to LSM by calling the script **lsm-register.sh** (from Linux/Mac) or **lsm-register.bat** (from windows). This script takes as argument the name of metadata file.

Syntax:

    ./lsm-register.sh <metadata_filename>  
    lsm-register.bat <metadata_filename>  

Example:

    ./lsm-register.sh virtual-sensors/opensense1.xml.metadata
    lsm-register.bat virtual-sensors\opensense1.xml.metadata

## Pushing data to LSM

In order to push data to LSM, the LSMExporter processing class needs to be used. This class can be found in package (org/openiot/gsn/vsensor). LSMExporter loads metadata from the metadata file and uses it to push annotated data to LSM whenever new data arrives from connected wrappers.