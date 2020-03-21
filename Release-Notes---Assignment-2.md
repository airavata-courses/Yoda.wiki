## Release 2 - Task Summary
- Containerization of each service using docker.
- Clustering of the application using Kubernetes to make the application highly scalable and available.
- Setup CI/ CD pipeline for seamless integration and deployment.
- Performing Load balance testing on each service using JMeter.
- Setting up kubernetes master-slave cluster in Jetstream using Openstack SDK.
- Alleviate application level concerns faced after Release 1.

## Tasks accomplished - How the project has improved
- With containerization, the project has become platform independent. This means that, there is no more an issue of setting up the whole application in various environments like Windows/Mac/Linux, as the system is omnipresent.
- Setup kubernetes master-slave cluster architecture with single master and two slaves, running inside the same network.
- Setup distinct kubernetes deployment for each service, which are able to scale with respect to the load, irrespective of the other services.
- Utilised Travis CI to enable continuous integration, which is triggered via changes towards specific services.
- (add comments on realtime service updation).

## Docker
Used docker to containerize the the microservices and the user interfacce to work outside the box in any environment where docker is present. We have dockerized our 5 microservices and the API gateway server and the user interface.
These docker images are updated via the CI/CD pipeline after each new change to any of this containers.
The updated docker images of each microservice can be pulled from the docker hub.

Credentials for docker hub: `docker ID: teamyoda; password: teamyoda123`

## Kubernetes
We have used master-slave cluster architecture to setup the application as deployments in Jetstream.
We have 1 master node and 2 worker node to run the application and provide fault tolerance and high scalability.
Each microservice is deployed using separate deployment files with each microservice having 3 replicas in the beginning, with horizontal autoscaling setup for each deployment.

The IP for master and worker nodes:
 > yoda-master  => 149.165.171.52

 > yoda-worker1 => 149.165.171.39

 > yoda-worker2 => 149.165.171.42

### Steps to check and edit kubernetes pods

[Follow these instructions](https://github.com/airavata-courses/Yoda/wiki/Release-Notes---Assignment-2#steps-to-reciprocate-kube-dashboard-and-do-fault-testing)


### **INFO: The master node should not be deleted as part of testing.**

## Auto setup project with bash script
[Scripts to auto deploy](https://github.com/airavata-courses/Yoda/wiki/Auto-Deploy-Scripts)

## Contribution guidelines

Link towards Contribution guidelines for testing CI/CD.
[Contribution Guidelines](https://github.com/airavata-courses/Yoda/wiki/Yoda-Contribution-Guidelines)

## List all the branches and availability of each inside github

* ### User Interface
This acts as an interface which is responsible for communicating with other services to fetch the data requested by user and display the desired results.
<br/>
Branch URL :
[https://github.com/airavata-courses/Yoda/tree/UserInterface](https://github.com/airavata-courses/Yoda/tree/UserInterface)

* ### Gateway Server:
This layer acts as a middleware service to establish connection with every other service in the application and ensures the correctness of features.
<br/>
Branch URL :
[https://github.com/airavata-courses/Yoda/tree/GatewayServerAPI](https://github.com/airavata-courses/Yoda/tree/GatewayServerAPI)

* ### User Service:
This service is responsible for user login/registration related features. All user validations are handled by this service.     
Branch URL :
[https://github.com/airavata-courses/Yoda/tree/UserAPI](https://github.com/airavata-courses/Yoda/tree/UserAPI)

* ### Data Retrieval Service
This service is used to generate a session_id for the particular user and to propagate the details of the users request on to the model service.
<br/>
Branch URL :
[https://github.com/airavata-courses/Yoda/tree/DataRetrivalAPI](https://github.com/airavata-courses/Yoda/tree/DataRetrivalAPI)

* ### Data Model Service
Main aim of this service is to fetch data from the nexrad job with the users request and successfully transfer the data to Data PostProcess service.
<br/>
Branch URL :
[https://github.com/airavata-courses/Yoda/tree/DataModelAPI](https://github.com/airavata-courses/Yoda/tree/DataModelAPI)

* ### Data PostProcess Service
Data received from Data Model service is analysed and the graph for the same is plotted using python libraries. The generated image is stored via imgur cloud and the necessary data to fetch the results are passed on to the session management service to data handling.
<br/>
Branch URL :
[https://github.com/airavata-courses/Yoda/tree/DataPostProcessorAPI](https://github.com/airavata-courses/Yoda/tree/DataPostProcessorAPI)

* ### Session Management Service
This service is responsible for maintaining the user activities done while running the nexrad jobs. It stores all the necessary information in MongoDB and fetches them as required for facilitating user activities.
<br/>
Branch URL :
[https://github.com/airavata-courses/Yoda/tree/SessionManagement](https://github.com/airavata-courses/Yoda/tree/SessionManagement)

* ### RealTime Service
This service takes as argument from the user,the location to which they require the real time data. Then it internally uses external API calls to fetch the realtime data and display it to the user.
 <br/>
Branch URL 
[https://github.com/airavata-courses/Yoda/tree/RealTimeAPI](https://github.com/airavata-courses/Yoda/tree/RealTimeAPI)


## Steps to reciprocate kube dashboard and do fault testing

> Before trying to ssh into the machine, please contact any of the developers for assistance on adding your public ssh key as an authorized access member in [Contacts](https://github.com/airavata-courses/Yoda/wiki/Yoda-Contribution-Guidelines#testing-kubernetes).

- `ssh -i <your-ssh-name> ubuntu@149.162.171.52` to ssh into the master node.
- `kubectl get pods` to access data of all running kubernetes pods
- `kubectl delete pods/<pod_name>` to delete the pod.
- `kubectl get pods` again to check if new pod was auto deployed.


## Showcase JMeter testing report for fault tolerance
* ### 1 instance
For 1000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/1%20replica%20-%201000.png)

For 3000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/1%20replica%20-%203000.png)

For 5000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/1%20replica%20-%205000.png)

* ### 3 instances
For 1000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/3%20replicas%20-%201000.png)

For 3000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/3%20replicas%20-%203000.png)

For 5000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/3%20replicas%20-%205000.png)

* ### 5 instances
For 1000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/5%20replicas%20-%201000.png)

For 3000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/5%20replicas%20-%203000.png)

For 5000 Requests
![](https://github.com/airavata-courses/Yoda/blob/jmeter/Jmeter%20Analysis/5%20replicas%20-%205000.png)

|            | 1 instance                         | 3 instances                        | 5 instances                         |
|------------|------------------------------------|------------------------------------|-------------------------------------|
| 1000 users | Throughput-47.1/sec Error - 7.2 %  | Throughput-43.5/sec Error - 2.8 %  | Throughput-88/sec Error - 19.4 %    |
| 3000 users | Throughput-5.7/sec Error - 21.93 % | Throughput-27.2/sec Error - 33.2 % | Throughput-129.8/sec Error - 20.4 % |
| 5000 users | Throughput-13.1/sec Error - 55.2 % | Throughput-46.7/sec Error - 53.6 % | Throughput-17.3/sec Error - 15.88 % |
## Improvements for future

