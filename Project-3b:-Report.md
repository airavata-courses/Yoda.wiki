# Project 3, Part 2

## Table of Contents

- [Pre Requisites](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#pre-requisites)
- [Links](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#links-for-reference)
- [Final Problem Statement](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#final-problem-statement)
- [Differences from Initial Statement](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#differences-from-the-initial-statement)
- [Problem Statement Development](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#problem-statement-development)
- [Methodology](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#methodology)
- [Implementation](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#implementation)
  - [Phase 1](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#phase-1-setup-istio-and-attach-sidecars-with-each-service)
  - [Phase 2](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#phase-2-setup-canary-updation-rule)
  - [Phase 3](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#phase-3-setting-up-security-and-ingress-egress-gateways)
  - [Phase 4](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#phase-4-adding-observabliity-feature-to-the-application)
- [Evaluation](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#evaluation)
  - [Phase 1](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#phase-1-setup-istio-and-attach-sidecars-with-each-service-1)
  - [Phase 2](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#phase-2-setup-canary-updation-rule-1)
  - [Phase 3](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#phase-3-setting-up-security-and-ingress-egress-gateways-1)
  - [Phase 4](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#phase-4-adding-observabliity-feature-to-the-application-1)
- [Conclusions and Outcomes](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#conclusions-and-outcomes)
- [Team Member Contributions](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#team-member-contributions)

## Pre Requisites

Access to the master node has to be requested by contacting any of the team members to add your public ssh key as authorized key in the master node.

The master node can be then accessed from your workstation as follows:
  - ssh -i <**path to your public key**> ubuntu@149.165.171.52

This needs to be remembered, while viewing any evaluation criteria that requires you to run from the master node.

## Links for Reference

- [Weather Dashboard Application](http://149.165.171.52:30690/)
- [Kiali](http://149.165.171.52:30038/kiali/)
- [Grafana](http://149.165.171.52:32241/?orgId=1)
- [Prometheus](http://149.165.171.52:30328/graph)


## Final Problem Statement

The present system that we had built as a part of the course was a product of a microservice architecture, which was decoupled and stabilized by using docker to build images of different services and kubernetes to utilize these images to deploy pods which setup the web application for external use with the help of JetStream. This induced a requirement to handle the developing traffic with the growing number of requests. Thus, we implemeted various service mesh technologies which can be utilized to control, observe and upgrade the traffic and the services involved with the application.

The final problem statement hence can be formulated as:

- Maintaining a scalable and fault tolerant application with proper load balancing and traffic control of requests.
- Implement seamless upgradation of services by setting up **canary** deployment strategies.
- Set up ingress/egress gateway for secure connection and implement service level security for TCP and HTTP requests.
- Inject observability to visualize the effects of implementing service mesh technologies.

## Differences from the initial statement

The current problem statement is mostly aligned with the original proposed statement. We have tried to keep our development focused on addressing the initially proposed problems that arose with the web application we were running.

The initial problem statement did not involve any fixed target technology that was being used to implement various service mesh handling features, but during the course of development we have fixed the main driver technology to be **Istio**, owing to the open source avaiability of Istio as well as its support in integrating other open source resources.


## Problem Statement Development

During the research phase preceeding the development of the above mentioned service mesh concepts, our team had taken the chance to understand how a service mesh works in a production environment and how we can mirror professional level service mesh which handles the features that we requires.

Thus we researched on the various open source or otherwise, service mesh technologies presently in the market, which are viable for our use.

The various suggestions that we had encountered are as follows:
- [Istio](https://istio.io/)
- [Linkerd](https://linkerd.io/)
- [Consul Connect](https://www.consul.io/docs/connect/index.html)

We had also tried to evaluate the above different available options and choose the best fit. We had used several resources and done extensive research to choose an ideal fit, which will be compatible with the Cloud service that we were using **JetStream**.

- [Service Mesh Comparison](https://platform9.com/blog/kubernetes-service-mesh-a-comparison-of-istio-linkerd-and-consul/)

Upon discussion with the entire team, and comparing the viable options, we choose to go with the open source technology **Istio**.

Apart from  considering which is the viable technology to use, we also investigated on how other open source Apache Airavata projects have utilized these service mesh features. For this we tried to investigate with the two open projects, [MFT](https://github.com/apache/airavata-mft) and [Custos](https://github.com/apache/airavata-custos/tree/develop/custos-core-services).

After investigating, we came to an understanding that MFT does not have service mesh capability till date.

Also, we understood that Custos makes use of Envoy sidecars and Linkerd acting as a Control Plane. Here Custos made use of SSL/ TLS encryption for outside cluster traffic as well SSL security for internal traffic.

We reached out to the Custos dev mailing list for more understanding on implementing the security for internal and external traffic with the cluster.

[Custos Security Mail Chain](https://lists.apache.org/thread.html/r63fa5c94e96a3921d3fab485bbc4990673fcb61832769e94041bb7d3%40%3Ccustos.airavata.apache.org%3E)

We concluded our research and finalized on implementing a service mesh orchestrator using Istio, Envoy and Flagger on our available microservice web application.

We planned to implement and test the functionality in our own system, as a precursor to implementing/ migrating the implementation to as a contribution to the existing **MFT** open source project.


## Methodology

In the last phase, we had implemented the application and run in the kubernetes cluster. As shown in the problem statement, we had identified four major areas where our application was lacking in terms of handling the complexity of the service mesh that was generated.

The methodology we used to determine which features we need to concentrate while developing service mesh technologies are as follows:

1. Traffic routing and scaling: Upon running JMeter testing for various levels of request size, we came to understand that our application is not internally routing and scaling depending on the request and is failing to cope with the increasing number of requests coming to the application at the same time. This made us derive a solution to cope with the auto scaling and auto traffic route mechanism, which we utilised istio's traffic routing schemes, using destination rules and virtual services to implement.
2. Upgrade and downtime: During the application development, we had implemented a derivative of blue green deployment, by applying image update policy upon successful travis build. But, this would incur downtime, as this would necessarily terminate services at the same time as creating a new one. Thus we planned to tackle the issue of downtime and upgrade application seamlessly, using canary deployments, which would only update the new upgrade in the microservice, once it can handle the load. This we implemented using the help of Flagger.
3. Security and Authorization: We had no control on who could access our application and which all endpoints where publicly available for everyone to access or attack into. For this, we setup an ingress gateway to publicly access just the front end part of the application, and also setup mutual TLS policy to secure the inter service communication. This also takes care of blocking requests coming from other namespaces.
4. Observability and tracking: After the second phase, we had no methods to understand and observe how the traffic is routed, nor any means to collectively get logs and metrics regarding the application. We then understood how Istio can help us achieve observability and used istio's components namely Kiali, Grafana and Prometheus to achieve the various observability features we required.

## Implementation
Describe how you implemented your solution. Provide links to your GitHub contributions.

### Phase 1: Setup Istio and attach sidecars with each service.

This is the starting phase of implementing service mesh features for our application. Here we followed istio's istioctl setup logic to install istio in our master node using 
> ` curl -L https://istio.io/downloadIstio | sh -`

This will download the binaries of the latest stable Istio release on to the master node. After this was done, we exposed istioctl command to be accessed globally by moving:
> istioctl bin command from `istio-1.5.1/bin` to `/usr/local/bin`

This gave istioctl access to the whole cluster. Then we applied the istioctl manifest to install istio in kubernetes as deployments in its own namespace **istio-system**.

The istioctl manifest applies using kubectl [istio-install.yaml](https://raw.githubusercontent.com/airavata-courses/Yoda/Istio/istio-install.yaml)

Once istio is installed in the cluster, we have to attach istio to the namespace where our application is located. For this we run the below command:

> `kubectl label namespace default istio-injection=enabled`

Now, once we restart each deployment for our project, Istio will automatically inject Envoy sidecars to each of the pod in our cluster.

### Phase 2: Setup Canary Updation rule.

In this phase, we implemented the canary build update system using Flagger.
> Flagger is a progressive delivery tool that automates the release process for applications running on Kubernetes. It reduces the risk of introducing a new software version in production by gradually shifting traffic to the new version while measuring metrics and running conformance tests.

Flagger needed updation of the kubernetes deployment file by adding the Canary file to add Canary update rule and adding update strategy as rollingUpdate in the deployment file. Example of such edit for Frontend microservice is here: [Front End Deploy](https://raw.githubusercontent.com/airavata-courses/Yoda/UserInterface/ui/kubernetes_dev.yml), [Canary Rule](https://raw.githubusercontent.com/airavata-courses/Yoda/UserInterface/ui/kubernetes_dev.yml).

Inorder to implement autoscaling, we need to also add a Horizontal Pod Autoscaler rule as well to each of the microservice we are trying to modify.

An example of such a file can be found in [HPA](https://raw.githubusercontent.com/airavata-courses/Yoda/UserInterface/ui/kubernetes_dev.yml).

The canary update  with the help of the image update script called from travis on successful build, will initialize a canary deployment if the image pull and install is okay.

Now, flagger takes over by automatically shifting traffic from old pod to the new one, incrementally and checking the health and status of the requests flowing to the new version. If it remains stable throughout, the new pods are switched in for the old pods, which are terminated after the traffic is fully migrated to the new pods and promoting new pods as the current standard.

Flagger also takes care of the feature that upon failing to properly respond to the traffic routing on new files, it will auto roll back the service to the older version.

### Phase 3: Setting up security and Ingress/ Egress gateways:

- In this phase, we ensured that our workloads only communicate using mutual TLS. We configured sidecars to use mutual TLS when calling other workloads. Mutual TLS was implemented by adding a PeerAuthentication file. By default, Istio configures the workloads using PERMISSIVE mode, which implies that a service can accept both plain text and mutual TLS traffic. The PeerAuthentication file changes the default configuration from PERMISSIVE mode to STRICT mode, meaning, the service will allow only mutual TLS traffic. The mTLS deployment can be found here [mTLS authentication](https://raw.githubusercontent.com/airavata-courses/Yoda/Istio/peerAuthentication.yaml)

- For implementing Ingress gateway, we had to generate a gateway file which will route traffic coming into the network on a particular service which we want to define. In our case, this will be the front end deployment, which will be used as the ingress location. The file which was used can be verified in [Ingress gateway](https://raw.githubusercontent.com/airavata-courses/Yoda/Istio/yoda-gateway.yaml)

- Egress gateway is the way to define the rules, on which domains are being accessed from the cluster i.e. the application. For this, we have written a service entry file, which will let istio know that these are the domains accessed from the application. A service entry that takes care of such domains is defined here -> [Service Entry](https://raw.githubusercontent.com/airavata-courses/Yoda/Istio/serviceEntry.yaml).


After setting up the Ingress gateway we have to setup a gateway URL, (not compulsory), inorder to get the address to access the application.

We can find the IP as well as PORT in which ingress gateway is routing traffic by the following commands:

```
export INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="http2")].nodePort}')

export SECURE_INGRESS_PORT=$(kubectl -n istio-system get service istio-ingressgateway -o jsonpath='{.spec.ports[?(@.name=="https")].nodePort}')

export INGRESS_HOST=149.165.171.52

export GATEWAY_URL=$INGRESS_HOST:$INGRESS_PORT

echo http://$GATEWAY_URL/
```


### Phase 4: Adding observabliity feature to the application:

Even though the application is integrated with istio for managing the service mesh, we still dont have a view or a graphical interface to interact and understand how the application is connected. We also need to have a view where we can view the logs and even check the traffic routed. 

For this we need to utilize the addon Components that istio provides, Kiali, Grafana and Prometheus.

This was installed while setting up setting up istio in the cluster. We can install these by applying this command while setting up istio.

> `istioctl manifest apply --set values.pilot.env.PILOT_HTTP10=1 --set values.kiali.enabled=true --set values.grafana.enabled=true --set "values.kiali.dashboard.jaegerURL=http://jaeger-query:16686"`

Before applying this config we need to setup a SECRET for kiali, to setup the username and password. That can be done as follows:

```
KIALI_USERNAME=$(read -p 'Kiali Username: ' uval && echo -n $uval | base64)
KIALI_PASSPHRASE=$(read -sp 'Kiali Passphrase: ' pval && echo -n $pval | base64)
NAMESPACE=istio-system
```

This will setup these variables for use by the config file to set a secret with kubernetes.
This config i.e. secret will be used by kiali when it is getting installed with istio.

The config is as follows:

```
cat <<EOF | kubectl apply -f -
apiVersion: v1 
kind: Secret
metadata:
  name: kiali
  namespace: $NAMESPACE
  labels:
    app: kiali
type: Opaque
data:
  username: $KIALI_USERNAME
  passphrase: $KIALI_PASSPHRASE
EOF
```
> Now this will install all the necessary services for us. Inorder to access these outside the cluster we need to edit each of the service and update the type of the service from ClusterIP to NodePort.

After completion, we can access these dashboards by appending the nodeIP with the port for each service.

## Evaluation

We evaluated the implementation of the service mesh in our application in phases, as we were developing in phases.

This below documentation would help in evalutaing each phase with respect to the work done in the these phases.

This part will just cover the steps through which you can evaluate each phases. In essence there will be code snippets which you can run on the either the master node of the kubernetes cluster, from the application or via viewing any of the dashboards. 

For each test, it will be mentioned beforehand which area it can be tested from.

### Phase 1: Setup Istio and attach sidecars with each service.

In this phase, we setup istio and attached the sidecars to each of the services. 

1. The istio install verification can be done by running the following command in the master node:
`istioctl verify-install`

> This query is to actually verify whether we can install istio in our system. But once, it is installed, if we run it again, it should throw an error for already installed istio.

![](https://github.com/airavata-courses/Yoda/blob/Images/verify-install.png)

2. You can also verify if the istio has deployed all required services to the cluster. This can be done by running the following command:
`kubectl -n istio-system get all`

![](https://github.com/airavata-courses/Yoda/blob/Images/isito_get_all.png)

3. To test if the sidecars are injected automatically is a bit tricky. Even though istio supports auto-injection. We have to re deploy our application for the first time after istio installation to re deploy the sidecars. To test if each pod has an attached sidecar, we can use the following command:
`kubectl describe pod <pod_name>`.

example: `kubectl describe pod data-model-dev-primary-7c5b74fbcd-fftx`

![](https://github.com/airavata-courses/Yoda/blob/Images/describe_pod.png)

As you can see, this shows the containers present in the pod, in which one of them is the envoy sidecar which was auto injected.

### Phase 2: Setup Canary Updation rule.

In this phase, we had concentrated on implementing canary build logic for all of our services in our cluster. For this we utilized a open source technology called Flagger which is compatible with Istio.

> This was mainly referenced from the link : [Flagger Istio](https://docs.flagger.app/tutorials/istio-progressive-delivery).

1. Installed flagger using kustomize as follows: <br/>
   Run the command: `kubectl apply -k github.com/weaveworks/flagger//kustomize/istio`

2. We have used the flagger kustomize installer to install flagger on our system, which will tag itself with the istio installation. 
   <br/>This can be cross verified by running: `kubectl -n istio-system get deployment`
<br/>Here you will be able to see that flagger is attached as a deployment to the istio system.
![](https://github.com/airavata-courses/Yoda/blob/Images/get_deployment.png)

3. Now for updating our services in a canary method we have to first define a canary kind configuration file for that service. An example of the configuration file: [Canary for Front end](https://raw.githubusercontent.com/airavata-courses/Yoda/UserInterface/ui/canary.yaml)

4. Now once we have setup our canary file, we can optionally implement a HPA kind configuration, which will auto implement horizontal pod scaling. This hpa config can be accessed inside the canary file.
Example of such a hpa file: [Hpa for front end](https://raw.githubusercontent.com/airavata-courses/Yoda/UserInterface/ui/hpa.yaml)

5. We can verify that canaries and hpa for all services are deployed in the cluster by running the following commands.
   ```
   - kubectl get canaries - for getting all the deployed canaries
   - kubectl get hpa - for getting all the hpa attached to each pod
   ```
    If you notice while getting all hpa, you can see that the service pods which were scaled out by the canary are also present, which will have 0 replicas and the primary set service will have the specified number of replicas.
</Insert screenshot/>

6. We can test the canary deployment by updating any of the microservice and watching the canary in action. This can be done as follows:

    - Update any of the microservices as explained here: [Contribution Guidelines](https://github.com/airavata-courses/Yoda/wiki/Yoda-Contribution-Guidelines)
    - Now go to the master node and run the command: `watch kubectl describe canary <deployment name>`

    This will show the updated status whenever the traffic updates and then promotes the new update as primary if all goes well.

![](https://github.com/airavata-courses/Yoda/blob/Images/ScaleDown.png)
<Enter>

### Phase 3: Setting up security and Ingress/ Egress gateways:

This phase was used to setup security for the application as well as setup the ingress and egress gateways for the applictation.

1. For setting up security, we setup a config called PeerAuthentication, in which we specify which namespace which has to be protected with the mode. if it is STRICT, then no requests from any other service outside of the namespace will be allowed.
   The file for setting up peer authentication is as: [Peer Authentication](https://raw.githubusercontent.com/airavata-courses/Yoda/Istio/peerAuthentication.yaml)

    - You can check if the authentication rule is applied by running the command: `kubectl get peerauthentication`

2. For setting up the ingress gateway, we have to setup a Gateway config, which will set the ingress gateway as the default istio-ingressgateway and attach that to the service that is defined. We can set which hosts to accept the request from, which can be configured, depending on the application requirement.
<br/>
   - The gateway config can be viewed as: [Gateway Config](https://raw.githubusercontent.com/airavata-courses/Yoda/Istio/yoda-gateway.yaml)

   - We can also verify whether the gateway rule was applied properly by running: `kubectl get gateway` and see that the gateway was applied with the same name as the config file.

3. For setting up the egress gateway, we have to setup the ServiceEntry configuration, for the service that is going to post/ upload content outside the application. This rule mainly configures the outward traffic from the application, to restrict the possible accessing of unwanted sites by the application. Thus, protecting it from both ways. An example of the service entry can be found in: [Service Entry](https://raw.githubusercontent.com/airavata-courses/Yoda/Istio/serviceEntry.yaml)
<br/>
    We can also verify that we have setup the service entry by applying the command: `kubectl get serviceEntry` and it will show the hosts that are accesible from the application.

All of the above configurations are also viewable from the kiali dashboard as well. For this we need to go to the graph section in the kiali dashboard and then analyze by setting various filters.

### Phase 4: Adding observabliity feature to the application:

This phase purely concentrates on implementing observability features for viewing how our system is performing and how our metrics are being generated.

To install these add on components through kiali, we followed the steps explained in the Implementaion section: Phase 4.

Now we can access each of the available dashboards and perform operations on them as explained below.

Please refer to the [Links](https://github.com/airavata-courses/Yoda/wiki/Project-3b:-Report#links-for-reference) section to get the links to each dashboard.

**Kiali**
<Enter>

> Authentication:
  username: admin
  password: admin

Kiali is an observability console for Istio with service mesh configuration capabilities. Kiali helps you define, validate, and observe the connections and microservices of your Istio service mesh. It provides basic structure of your service mesh and also provides the health of your mesh.
The below image show a high-level view of service interactions.
<Enter>

![](https://github.com/airavata-courses/Yoda/blob/Images/KialiGraph.png)
<Enter>

![](https://github.com/airavata-courses/Yoda/blob/Images/ezgif.com-video-to-gif.gif)
<Enter>

**Grafana**
<Enter>

Grafana is a web-based interface for viewing service mesh traffic data. It displays the metric graphically.
Below image shows Performance Dashboard along the Service DashBoard
<Enter>

![](https://github.com/airavata-courses/Yoda/blob/Images/graphanaPerformaceDashBoard.png)
<Enter>

![](https://github.com/airavata-courses/Yoda/blob/Images/graphanaServiceDashBoard.png)

**Prometheus**
<Enter>

Prometheus is a tool which istio provides for displaying logs captured which are emitted by the envoy side car attached to each pod.
<Enter>

![](https://github.com/airavata-courses/Yoda/blob/Images/prometheus_cpu_rate.png)
<Enter>

![](https://github.com/airavata-courses/Yoda/blob/Images/prometheus_http_requests.png)
<Enter>

## Conclusions and Outcomes

The development and implementation of such system which is governed and controlled via service mesh technology like Istio has given much more power to otherwise cluttered microservice architecture. This system, at present is much more friendly for understanding via the dashboards, and also easy to maintain and scale upon need.

After evaluation of each phases it is clear that all the necessary problems were tackled and we have successfully implemented various service mesh technologies.

We can now use this learning, as a stepping stone to try and contribute towards Apache open source project, MFT where there is no real implementation of Service Mesh yet. 

The main outcome of this phase of the project is to make this learning and demonstration as an example and a starter guide for people who wants to get acquainted with service mesh technologies, which as mentioned above can be used to contribute to other areas.

## Team Member Contributions
Summarize what each team member contributed. Each team member should list git commits, issues, pull requests, and discussion list posts to substantiate effort.

 
**Goutham Gopal**

| Issues                                                     | Issue Title                                                                |
|------------------------------------------------------------|----------------------------------------------------------------------------|
| [218](https://github.com/airavata-courses/Yoda/issues/218) | Setup Kiali, Grafana, prometheus                                           |
| [219](https://github.com/airavata-courses/Yoda/issues/219) | Change automated deploy scripts                                            |
| [220](https://github.com/airavata-courses/Yoda/issues/220) | Enhance the travis file for all services to support dynamic image updation |
| [223](https://github.com/airavata-courses/Yoda/issues/223) | Setup istio service mesh                                                   |
| [224](https://github.com/airavata-courses/Yoda/issues/224) | Setup ingress gateway                                                      |
| [225](https://github.com/airavata-courses/Yoda/issues/225) | Setup virtual service for DataModelAPI                                     |
| [226](https://github.com/airavata-courses/Yoda/issues/226) | Setup destination rule                                                     |
| [227](https://github.com/airavata-courses/Yoda/issues/227) | Setup virtual service for DataPostProcessorAPI                             |
| [228](https://github.com/airavata-courses/Yoda/issues/228) | Setup virtual service for DataRetrievalAPI                                 |
| [229](https://github.com/airavata-courses/Yoda/issues/229) | Setup virtual service for GatewayServerAPI                                 |
| [231](https://github.com/airavata-courses/Yoda/issues/231) | Setup virtual service for SessionManagement                                |
| [234](https://github.com/airavata-courses/Yoda/issues/234) | Implement traffic routing                                                  |
| [235](https://github.com/airavata-courses/Yoda/issues/235) | Move istio files to istio branch                                           |
|                                                            |                                                                            |

**Tanvi Thote**

| Issues                                                     | Issue Title                                        |
|------------------------------------------------------------|----------------------------------------------------|
| [216](https://github.com/airavata-courses/Yoda/issues/216) | Create canary deployment file for RealTime Service |
| [217](https://github.com/airavata-courses/Yoda/issues/217) | Create canary deployment file for UserAPI Service  |
| [221](https://github.com/airavata-courses/Yoda/issues/221) | Create canary deployment file for User Interface   |
| [230](https://github.com/airavata-courses/Yoda/issues/230) | Setup virtual service for RealTimeAPI              |
| [232](https://github.com/airavata-courses/Yoda/issues/232) | Setup virtual service for UserAPI                  |
| [233](https://github.com/airavata-courses/Yoda/issues/233) | Setup virtual service for User Interface           |


**Shruti Desai**

| Issues                                                     | Issue Title                                                             |
|------------------------------------------------------------|-------------------------------------------------------------------------|
| [211](https://github.com/airavata-courses/Yoda/issues/211) | Create canary deployment file for DataModelAPI Service                  |
| [212](https://github.com/airavata-courses/Yoda/issues/212) | Create canary deployment file for DataPostProcessorAPI Service          |
| [213](https://github.com/airavata-courses/Yoda/issues/213) | Create canary deployment file for DataRetrievalAPI Service              |
| [214](https://github.com/airavata-courses/Yoda/issues/214) | Create canary deployment file for Gateway Service                       |
| [215](https://github.com/airavata-courses/Yoda/issues/215) | Create canary deployment file for SessionManagement Service             |
| [235](https://github.com/airavata-courses/Yoda/issues/235) | Testing auto update image file for DataModel(canary deployment)         |
| [237](https://github.com/airavata-courses/Yoda/issues/237) | Testing auto update image file for DataPostProcessor(canary deployment) |
| [238](https://github.com/airavata-courses/Yoda/issues/238) | Testing auto update image file for DataRetrieval(canary deployment)     |
| [239](https://github.com/airavata-courses/Yoda/issues/239) | Testing auto update image file for GatewayServer(canary deployment)     |
| [240](https://github.com/airavata-courses/Yoda/issues/240) | Testing auto update image file for RealTime(canary deployment)          |
| [241](https://github.com/airavata-courses/Yoda/issues/241) | Testing auto update image file for SessionManagement(canary deployment) |
| [242](https://github.com/airavata-courses/Yoda/issues/242) | Testing auto update image file for UserService(canary deployment)       |


![](https://github.com/airavata-courses/Yoda/blob/Images/ezgif.com-video-to-gif.gif)
