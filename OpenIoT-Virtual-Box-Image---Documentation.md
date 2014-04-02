## Requirements

* Oracle Virtual Box available from [https://www.virtualbox.org/](Oracle VM VirtualBox
* OpenIoT Virtual Box Image available from TBA
* Recommended Configuration for Virtual Box
  * 2 GB Memory
  * 12 GB HDD (6 GB Linux, 3.5 GB Data expandable to 5.5GB using GParted tool for Ubuntu, 2 GB Swap)
  * Two core processing

## Deploying and Starting VM

* Install the oracle virtual box
* From the location where the VM is stored, double click the file OpenIoT-VM.vbox. A window as show below will open with the OpenIoT-VM settings
![Virtual Box Screenshot](Documentation/images/virtualbox/vm1.png)
* Click the Start icon to start the VM.

## Running OpenIoT Services
### Common Setup Configuration
* The username and password for the VM is located in a instruction.txt file in the downloaded VM Image package.
* The scripts required to run the OpenIoT services namely Scheduler, SDUM, Request Definition, Request Presentation, LSM Server, xGSN and Virtuoso are located in the Desktop under scripts directory

### OpenIoT Property File
An _openiot.propoerties_ file located in JBOSS configuration folder () provides the configuration information to OpenIoT services. Following are two openiot.properties files that 
  
* The OpenIoT VM determined by the openiot-properties can be deployed in the following run-time configurations 
  * Run all components locally
  * Use an existing installation of virtuoso and LSM-Server running on DERI's infrastructure

> Blockquote


### User

### Developer