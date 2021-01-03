This documentation will describe how to Install Fluentd on IBM Cloud. 

## Requirements/Prerequisites: 
IBM Cloud Pay-As-You-Go or Subscription [Account types](https://cloud.ibm.com/docs/account?topic=account-accounts). 
 
## Installation Steps: 
We are assuming that you have logged-in to [IBM Cloud](http://cloud.ibm.com). Now follow the steps below:
 
### Step 1: Provision a Kubernetes Cluster
* Click on the [Catalog link](https://cloud.ibm.com/catalog) in the top menu.
* Select  Services from left navigation menu of the Catalog page.
* Now Search for Kubernetes Service and click on it.

 #### Option 1: Create free Kubernates Engine:
* Price Plan: Free
* Now click **create** on the right to provision the free kubernetes cluster.
> Please wait for few moments to complete the cluster creation. 
 
 #### Option 2: Create Standard Kubernetes Engine with following attributes: 
* Price Plan: Standard
* Infrastructure: Classic
* Availability: Single Zone
* Geography: Europe 
* Worker Zone: London 02
* 4 VCPU
* 16 GB RAM
* Worker nodes per zone: 2

Enter the cluster name of your choice then click **Create** to provision.

>Please wait for few moments to provision the cluster. 
 
### Step 2: Deploy IBM Cloud Block Storage plug-in
* Just like the step 1, click on the Catalog in the top menu again.
* Search for  "Storage Block" and Click on it.
* Click on Create 
* Now give storage details 

> N.B. Select location as the cluster location. 

* Location > Europe > Single Zone > London 02
* Billing Method > 20 GB >Linux

* Click on “I have agreed to the terms and conditions listed below”.
Now a storage plugin will be available in the dashboard. 
 