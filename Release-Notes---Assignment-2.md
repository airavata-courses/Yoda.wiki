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

## Link towards Contribution guidelines page
[Contribution Guidelines](https://github.com/airavata-courses/Yoda/wiki/Yoda-Contribution-Guidelines)

## List all the branches and availability of each inside github



## Steps to reciprocate kube dashboard and do fault testing

## Showcase JMeter testing report for fault tolerance

## Improvements for future

