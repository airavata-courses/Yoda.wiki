# Project Proposal - Team Yoda

The weather dashboard is a distributed system hosted on Openstack Jetstream built using a microservice architecture. The services interact with each other and the outside world as a service mesh. There is a clear need for technologies that facilitate in managing the increasing complexity.

## Problem Statement

The current system only supports distributed architecture with individual services interacting via Kafka or Http, with request level authentication using JWT tokens for end users. The current application does not know when to re route to new serviec instance during request fail.

There is no resource to manage the service network complexity, like load balancing, seamless deployment or secure inter-service communication. 

Moreover, in the present scenario it is hard to keep track or observe the service logs, thus making it difficult to pinpoint errors and fix them.

## Proposed Solution 

The basic step to maintaining a scalable and fault tolerant application is to develop proper load balancing and traffic control of requests.

Also, we would like to implement seamless upgradation of services by setting up deployment strategies with well defined routing techniques favoring **zero downtime**.

Once this is done, it would be imperative to make our application more resilient by setting up ingress/egress security protocols as well as **inter-service communication authentication**.

At last, we plan to inject an observability metric to our application, to facilitate the developers.

## Plan of Action

Similar to the design of the proposed solution, we would like to split the implementation plan into four phases, to facilitate keeping track of the implementation in stages.

### Phase 1

- Using Istio or similar tool, we plan to implement control and  data plane (sidecar proxy) for each microservice. 
This iwll facilitate the **service discovery and registry** within our application.

- We plan to setup load balancing and traffic routing by setting up circuit breakers, enabling our application to autoscale and be omnipresent even during service failures.

### Phase 2

- In this phase, we would like to touch base with the deployment strategies in place, utilize the features provided by Istio or other service mesh technologies to implement patch deployment i.e canary deployment/ blue-green deployment.
  
- We intend to test this feature, by trying to inject a upgradation to the existing feature, or by injecting a new pipeline to our system and measuring the application availability/ downtime.

### Phase 3

> Once the application is setup to utilize seamless upgradation, we want to improve upon the security aspects of the application.

- We would like to implement security at our endpoints using ingress/egress rules. This helps in blocking unrestricted access to the application services from outside.
- We would also like to implement mTLS amongst services utilizing Envoy.

### Phase 4

> Although our application, by this point would be fault tolerant and resilient, it still lacks observability, i.e. developers would still find it difficult to debug errors or crashes without proper reporting.

- We would like to implement observability features in various level metrics, i.e proxy, service and control plane level.
- These various levels of metrics are generated using the help of Envoy and Istio and using Prometheus to display it to the developer/ user.