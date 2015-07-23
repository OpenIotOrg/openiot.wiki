At the moment this is an unsorted list of features, not a proper roadmap with dates.

* General
  * Proper definition of actuators in the architecture.
  * Define how to deal with different types of mobile sensors.

* GSN
  * Merge metadata with xml to reduce configuration duplication.

* LSM
  * Allow observations with multiple observed properties.
  * Handle all value types properly, not just double.
  * Check and deal with units of new observations as set in the sensor type.
    * Sensor type should define units of observations.
    * Inserted observations that have different units will have their values converted, or cause an error.
  * Improve sensor type & sensor instance management (Create Read Update Delete).
  * Proper restful interface (SensorThingsAPI like).
  * Proper definition of actuators in the architecture and ontology.
