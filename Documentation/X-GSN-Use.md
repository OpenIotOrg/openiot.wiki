# Semantic annotation of Sensors
## Configuring GSN for integration with LSM
In order to connect GSN with LSM, you need to edit the file **conf/lsm_config.properties**. There, you need to specify user credentials and LSM schema to use. See following sample:

    username=user
    password=pass
    metaGraph=http://lsm.deri.ie/OpenIoT/demo/sensormeta#
    dataGraph=http://lsm.deri.ie/OpenIoT/demo/sensordata#

## Creating sensor metadata
## Registering sensors to LSM