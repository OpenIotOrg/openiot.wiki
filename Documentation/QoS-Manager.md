QoS Manager is a stand-alone component interfacing the OpenIoT Cloud Broker (CB) (part of the CUPUS middleware) and  [X-GSN]. It has three key functionalities: 

(1) QoS subscription monitoring and management, whereby the QoS Manager aggregates multiple sensor data subscriptions (queries) and determines global application requirements with respect to sensor data acquisition;

(2) QoS publication monitoring and management, whereby the QoS Manager aggregates monitored sensor data publications, and manages the sensor data acquisition in order to optimize energy and bandwidth consumption while meeting application requirements;

(3) QoS collects all sensor readings and forwards them to the OpenIoT cloud database, by using [[X-GSN]].


* [[Use|QoS-Manager-Use]]
* [[Develop|QoS-Manager-Develop]]