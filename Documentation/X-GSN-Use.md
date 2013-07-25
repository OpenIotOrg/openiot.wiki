# Semantic annotation of Sensors
## Configuring GSN for integration with LSM
In order to connect GSN with LSM, you need to edit the file **conf/lsm_config.properties**. There, you need to specify user credentials and LSM schema to use. See following sample:

    username=user
    password=pass
    metaGraph=http://lsm.deri.ie/OpenIoT/demo/sensormeta#
    dataGraph=http://lsm.deri.ie/OpenIoT/demo/sensordata#

## Creating virtual sensor metadata
In order to associate metadata with a virtual sensor, you need to create a metadata file that will be associated with the virtual sensor. The metadata file has to be located in the same folder as the virtual sensor and needs to have the same name as the virtual sensor name appended with the extension **(.metadata)**. 

For example, a virtual sensor named _sensor1.xml_ will have an associated metadata file named _sensor1.xml.metadata_. 

Sample virtual sensors with associated metadata can be found in **(virtual-sensors/samples/LSM)**.

## Registering sensors to LSM

## Pushing data to LSM