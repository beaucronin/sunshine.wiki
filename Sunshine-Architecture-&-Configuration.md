The process by which sunshine configures an EC2 instance to execute a CESM model run is, unfortunately, a bit complex. 

In brief, sunshine starts an EC2 instance and uses `cloud-init` to configure it.

* launch: This script is executed by the user to start a new run. It starts a new EC2 instance with appropriate user-data for cloud-init, and also creates an entry in the `CESM_Instances` DynamoDB table 
* boot.sh
* user-data.sh
* 