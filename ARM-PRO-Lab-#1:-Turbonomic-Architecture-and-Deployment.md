# ARM PROfessional Lab#1: Turbonomic Architecture and Deployment
<img width="559" alt="Screen Shot 2023-01-04 at 11 05 39 PM" src="https://user-images.githubusercontent.com/120619503/210699659-565c44ce-9978-42fe-a875-b9312ccf67f9.png">


This Lab Manual is a supplement for the course slides. These lab exercise will help users to identify information throughout the Turbonomic user interface and be more hands-on to install/deploy Turbonomic application in a customer's OpenShift environment. Be sure to read the questions carefully and follow each step. Hints are provided for your reference. As you complete these labs, if you have any questions or comments, please email us at: IBM-Turbonomic-Education@ibm.onmicrosoft.com

## Requesting a cluster in IBM Cloud
### In this section, the lab exercises will walk you through the process of requesting your own ROKS (Red Hat OpenShift Kubernetes Service) Cluster in IBM Cloud.

1. Access the request site: [https://techzone.ibm.com/collection/custom-roks-vmware-requests](https://techzone.ibm.com/collection/custom-roks-vmware-requests)

_`HINT: You do not need to be connected to the IBM Cisco AnyConnect VPN to access the request site. Just prompt for your IBM W3 login is sufficient`_

> 1a) Under the _"Environments"_ section, select the option for **IBM RedHat OpenShift Kubernetes Service (ROKS)**
<img width="584" alt="1a" src="https://user-images.githubusercontent.com/120619503/210699719-8e0df6c6-5000-45f3-a9dc-4d0b398bcc1a.png">


> 1b) Select your reservation type and choose the _"Reserve Now"_ option
<img width="584" alt="1b" src="https://user-images.githubusercontent.com/120619503/210699728-98ee09bc-1688-441e-b2fc-61c1b154fb96.png">


> 1c) Provide a _"Name"_ and select the _"Purpose"_ of this Cluster. Enter the _"End Date"_ and _"Time"_ (maximum for up to 3 days). Select the _"Preferred Geography"_ of this Cluster
<img width="584" alt="Screen Shot 2023-01-04 at 11 09 10 PM" src="https://user-images.githubusercontent.com/120619503/210700558-794796cd-4e79-4b30-b23a-b0b8811deba3.png">


> 1d) When the request is submitted, you will get an email stating that _"Your environment is being provisioned"_
<img width="396" alt="Screen Shot 2023-01-04 at 11 09 26 PM" src="https://user-images.githubusercontent.com/120619503/210700581-5730d050-6c14-4513-96b3-dd1c985564e4.png">

> 1e) If the request fails, you will receive below message. You may either contact support or request a new cluster.
<img width="396" alt="Screen Shot 2023-01-04 at 11 26 05 PM" src="https://user-images.githubusercontent.com/120619503/210701634-a5d0e584-d3c7-4ec5-957a-f3486f520eb8.png">

***
2. Go to _"My Reservations"_ to view your current and past reservations

_`HINT: Once the status is updated to "Ready", your ROKS Cluster is available to use`_

<img width="584" alt="Screen Shot 2023-01-04 at 11 36 10 PM" src="https://user-images.githubusercontent.com/120619503/210702648-718b7b59-4d45-4439-9244-e124b19140a5.png">

***
3. You will receive an email stating that your environment is ready. Click on the ROKS Cluster URL link included in this email to view your Cluster
<img width="396" alt="Screen Shot 2023-01-04 at 11 36 35 PM" src="https://user-images.githubusercontent.com/120619503/210702729-965b4a15-cdbe-40f7-a203-7a1c689fa754.png">

> 3a) You may be required to join IBM Cloud using your **@ibm.com** email address to access your newly provisioned ROKS Cluster
<img width="396" alt="Screen Shot 2023-01-04 at 11 36 51 PM" src="https://user-images.githubusercontent.com/120619503/210702755-48a7edb2-1e0f-4d04-a8ac-7fd82c2414b5.png"> 
<img width="359" alt="Screen Shot 2023-01-04 at 11 43 02 PM" src="https://user-images.githubusercontent.com/120619503/210703412-d950f663-4e89-420c-8678-d18ad0efbcc3.png">

## Multi-Node Deployment in OpenShift
### In this section, the lab exercises will walk you through the process of accessing your ROKS Cluster in IBM Cloud and deploying Turbonomic application using OperatorHub.

4. Once you click on your Cluster URL, you should be able to view your cluster details
<img width="584" alt="Screen Shot 2023-01-05 at 1 02 38 AM" src="https://user-images.githubusercontent.com/120619503/210712623-2cc1db16-1d40-4917-90cd-c006bd5d74ce.png">

_`HINT: When you click on the "OpenShift Web Console" button, it will auto login as shown below and gives you full access to the Operator Hub for Turbonomic installation. Make sure that pop-ups are enabled`_

<img width="584" alt="Screen Shot 2023-01-05 at 1 02 55 AM" src="https://user-images.githubusercontent.com/120619503/210712633-8a595fd5-3020-4d25-b478-7463c6251e41.png">

5. Create a new Project and name it as _YourFirstName_
<img width="584" alt="Screen Shot 2023-01-05 at 1 15 19 AM" src="https://user-images.githubusercontent.com/120619503/210714249-d754b33e-ff9e-470b-8975-910e038ce106.png">

_`HINT: Got to Home--> Projects-->Create Project. The name of the project needs to be in lowercase`_

6. Deploy Turbonomic in this project via OperatorHub as shown below:
<img width="584" alt="Screen Shot 2023-01-05 at 1 15 35 AM" src="https://user-images.githubusercontent.com/120619503/210714279-310b7f4d-feab-4751-8e25-9c0f034d14ba.png">

_`HINT: Go to OperatorHub, search for the keyword "turbonomic". You will see several Turbonomic Platform Operator options.  Install the Certified version of the Turbonomic Operator`_

<img width="584" alt="Screen Shot 2023-01-05 at 1 22 48 AM" src="https://user-images.githubusercontent.com/120619503/210715210-5b44b452-5b0f-405a-8468-f805d26bfbb5.png">


7. Once installed, find the Turbonomic Platform Operator under **Installed Operators**
<img width="584" alt="Screen Shot 2023-01-05 at 1 23 03 AM" src="https://user-images.githubusercontent.com/120619503/210715283-1127ffd8-76f8-434d-a589-914e8c4ed430.png">

8. Click on _"Turbonomic Platform Operator"_, and then click _"Create Xl"_

<img width="584" alt="Screen Shot 2023-01-05 at 1 47 08 AM" src="https://user-images.githubusercontent.com/120619503/210718686-f46401de-9119-4ca0-8bb7-9d123da1e00c.png">

9. When creating **Xl**, you may use the Form view to configure some of the probes

<img width="584" alt="Screen Shot 2023-01-05 at 1 47 31 AM" src="https://user-images.githubusercontent.com/120619503/210718710-624916cc-d413-40a8-bb0d-5d17185c7fa6.png">

> 9a) Enable Vcenter, AWS, Azure, and GCP probes

<img width="584" alt="Screen Shot 2023-01-05 at 1 49 53 AM" src="https://user-images.githubusercontent.com/120619503/210719092-dea2b01d-f7e1-4cda-b1af-40a372bd4fe1.png">

> 9b) After reviewing the selections, click "Create" to create **Xl**

<img width="584" alt="Screen Shot 2023-01-05 at 1 50 11 AM" src="https://user-images.githubusercontent.com/120619503/210719112-57d167b7-1ae6-4dd4-882a-cab1148b4171.png">

10. Under **Projects: ReplicaSets**, you will see errors in the Events as shown below. To resolve this, you will need to update the OpenShift Security Context in the subsequent steps

<img width="584" alt="Screen Shot 2023-01-05 at 2 18 39 AM" src="https://user-images.githubusercontent.com/120619503/210723761-7f5d0827-9f80-497f-b5bb-0b80c3b4fd01.png">

> 10a) Find the Security Context for your Project by viewing its _yaml_ file and finding (copy) the value highlighted in red below:

<img width="584" alt="Screen Shot 2023-01-05 at 2 17 29 AM" src="https://user-images.githubusercontent.com/120619503/210723557-266f9d96-b57a-4df9-bf3c-2ebe962d16e8.png">

> 10b) Use the value copied in the previous step to update the **xl-release** _yaml_ file with the OpenShift Security Context as shown below. Make sure that the code is indented to align with the _tag_ line.  Click "Save"

``` 
    securityContext:
      fsGroup: 1000630000
```

> 10c) Turbonomic supports a remote database for historical data. This configuration allows for high availability, backups, and handling larger IO demands for larger environments or from remote SQL queries. Turbonomic currently supports MariaDB version 10.5.16 and MySQL 5.7. Using a remote database is the best practice for production environment. A containerized database should be used for demo, Proof of Concept (POC), or testing purposes only. In this lab, we will use a containerized database for Turbonomic deployment. To use a containerized database, comment out or remove the externalDbIP or externalDBName parameter from the **xl-release** _yaml_ file

<img width="584" alt="Screen Shot 2023-01-05 at 4 29 49 PM" src="https://user-images.githubusercontent.com/120619503/210883629-fa7795a3-b3dc-446e-a43d-8e3f096ee5f4.png">

> 10d) Confirm all pods are running and in **Ready state 1/1**. This could take a few minutes after saving the changes made in the _yaml_ file in the previous step

<img width="584" alt="Screen Shot 2023-01-05 at 2 16 11 AM" src="https://user-images.githubusercontent.com/120619503/210723317-ead42d56-a2f5-44ce-84ba-19642f0ad2fa.png">


_`HINT: Go to Workloads-->Pods, to check the status of the individual pods`_

11. Turbonomic supports a remote database for historical data. This configuration allows for high availability, backups, and handling larger IO demands for larger environments or from remote SQL queries. Turbonomic currently supports MariaDB version 10.5.16 and MySQL 5.7. Using a remote database is the best practice for production environment. A containerized database should be used for demo, Proof of Concept (POC), or testing purposes only. In this lab, we will use a containerized database for Turbonomic deployment.

> 11a) To use a containerized database, comment out or remove the externalDbIP or externalDBName parameter from the **xl-release** _yaml_ file

<img width="584" alt="Screen Shot 2023-01-05 at 4 29 49 PM" src="https://user-images.githubusercontent.com/120619503/210883629-fa7795a3-b3dc-446e-a43d-8e3f096ee5f4.png">


12. Edit the **xl-release** _yaml_ file to have Turbonomic create an OpenShift route to the **nginx** service

<img width="396" alt="Screen Shot 2023-01-05 at 1 11 28 PM" src="https://user-images.githubusercontent.com/120619503/210851569-d9853c79-6564-406a-8ae4-e8e85d7b03c0.png">

> 12a) Copy the following lines of code to update the **xl-release** _yaml_ file and save the changes. Make sure that the code is indented to align with _global_ line. Click "Save"

```
  nginx:
    nginxIsPrimaryIngress: false
  nginxingress:
    enabled: true
  openshiftingress:
    enabled: true
```

13. Under **Networking: Routes**, check the route for the **nginx** service. This is the URL to access your Turbonomic instance

<img width="584" alt="Screen Shot 2023-01-05 at 1 17 09 PM" src="https://user-images.githubusercontent.com/120619503/210851811-21ce9b8c-e62f-490d-b4ed-7817323e3b3d.png">

14. Click on the URL from the previous step.  You will need to set the credentials on first time login. For _**administrator**_ user, set the password as _**armpro**_

<img width="584" alt="Screen Shot 2023-01-05 at 1 17 27 PM" src="https://user-images.githubusercontent.com/120619503/210851851-5244a0b5-b91a-4019-8338-f003024287a6.png">

15. **Congratulations!** You have successfully deployed Turbonomic application in your OpenShift cluster. Please send the URL of your Turbonomic instance along with its credentials (if different than _**armpro**_) to the email addresses below:

                   divya.singal@ibm.com; IBM-Turbonomic-Education@ibm.onmicrosoft.com


***

***