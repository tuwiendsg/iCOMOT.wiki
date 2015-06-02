## 1. rSYBL Messages
Messages used currently by rSYBL are defined in https://github.com/tuwiendsg/rSYBL/tree/master/rSYBL-control-service-pom/rSYBL-cloud-application-dependency-graph/src/main/java/at/ac/tuwien/dsg/csdg/outputProcessing/eventsNotification. We can add later further messages, but this would be the initial request from the rSYBL side. 
### 1.1. Messages for service customers
Currently we have messages encoded in CustomEvent - these events can be of several types, including UNHEALTHY_SP. 

Message types & attributes:
* CustomEvent: Stage(START,FINISHED,FAILED), Type(NOTIFICATION, ERROR, UNHEALTHY_SP,ELASTICITY_CONTROL), cloudServiceID, targetID, message


### 1.2. Internal events 
Internal events can also be consumed, for monitoring purposes, by rSYBL users. Currently we have ActionPlanEvent & ActionEvent events for describing the generated action plan and respectively for describing each enforced action.

Message types & attributes:
* ActionPlanEvent: Stage(START,FINISHED,FAILED), Type(NOTIFICATION, ERROR, UNHEALTHY_SP,ELASTICITY_CONTROL),serviceID, constraints (list of objects with type constraint), strategies (list of objects with type strategy)
* ActionEvent: Stage(START,FINISHED,FAILED), Type(NOTIFICATION, ERROR, UNHEALTHY_SP,ELASTICITY_CONTROL),serviceID, targetID, actionID

## 2. MELA Messages
### 2.1. Messages for service customers
MELA could produce messages related to monitoring information and cost, and could consume messages related to new services added to be monitored, updated service structures, updated metric composition rules or service requirements. In general, messages could be generated using the helper JAXB classes used in the MELA core model: [MonitoredElement](https://github.com/tuwiendsg/MELA/blob/master/MELA-Core/MELA-Common/src/main/java/at/ac/tuwien/dsg/mela/common/monitoringConcepts/MonitoredElement.java), [MonitoredElementMonitoringSnapshot](https://github.com/tuwiendsg/MELA/blob/master/MELA-Core/MELA-Common/src/main/java/at/ac/tuwien/dsg/mela/common/monitoringConcepts/MonitoredElementMonitoringSnapshot.java), [Metric](https://github.com/tuwiendsg/MELA/blob/master/MELA-Core/MELA-Common/src/main/java/at/ac/tuwien/dsg/mela/common/monitoringConcepts/Metric.java), [MetricValue](https://github.com/tuwiendsg/MELA/blob/master/MELA-Core/MELA-Common/src/main/java/at/ac/tuwien/dsg/mela/common/monitoringConcepts/MetricValue.java), [Requirement](https://github.com/tuwiendsg/MELA/blob/master/MELA-Core/MELA-Common/src/main/java/at/ac/tuwien/dsg/mela/common/requirements/Requirement.java),  [CompositionRulesConfiguration](https://github.com/tuwiendsg/MELA/blob/master/MELA-Core/MELA-Common/src/main/java/at/ac/tuwien/dsg/mela/common/configuration/metricComposition/CompositionRulesConfiguration.java).


### Messages for service customers
* new metric value available
* metric value outside specified boundaries
* new cost computed
* cost outside speficied specified boundaries

### Messages from service customers
* new service to monitor
* service structure updated
* remove service from monitoring
* metric composition rules submitted/updated
* service requirements submit/update

### 2.2. Internal events 
no internal messages

## 3. Salsa Messages
SALSA could create a message on the change of the deployment state. Currently, information of deployment are exposed via RESTful API: [GET: "/services/{serviceID}"](https://github.com/tuwiendsg/SALSA/blob/master/salsa-core-pom/salsa-common/src/main/java/at/ac/tuwien/dsg/cloud/salsa/common/interfaces/SalsaEngineServiceIntenal.java). Then each service unit/service topology can be query via [SALSA core model](https://github.com/tuwiendsg/SALSA/tree/master/salsa-core-pom/salsa-common/src/main/java/at/ac/tuwien/dsg/cloud/salsa/common/cloudservice/model).
### 3.1. Messages for service customers
* A new deployment started: cloudserviceID, salsaIP, RESTEndpoint.
* Deployment done: Status(DEPLOYED, ERROR), cloudServiceID, serviceUnitID, serviceInstanceID, RESTEndpoint.

### 3.2. Internal events 
* Capability is called: salsaIP, cloudServiceID, serviceID, instanceID, actionName.

## 4. GovOps Messages
### 4.1. Messages for service customers
At the moment the customers consume GovOps functionality, by accessing the public (RESTful) APIs, provided by the framework. The reason for choosing this model is to enable technology independent communication (based on HTTP) and give the service consumers freedom to choose how they wish to implement higher-level GovOps processes.

The GovOps framework also supports customers to subscribe to basic events, e.g., to get real-time push notifications about the changes in the infrastructure. Please check the [GovOps wiki] (https://github.com/tuwiendsg/GovOps/wiki/GovOps-events) for more details on the available events.

In the future, if we have use cases which require more complex message oriented communication we can extend the GovOps to also support this specific type of communication.

### 4.2. Internal events 
Currently GovOps does not use or generate any internal events. All communication between the GovOps components and its agents is realized via REST API calls. Also, the integration of GovOps functionality within iCOMOT is done via the same APIs. 

## 5. Elise

###  5.1. Messages for service customers
* A query done: queryID, result.
* New information is available: queryID, result. (the whole query)

###  5.2. Internal events
* A new query submitted: eliseID, feedbackTopic, query.
* New information is available: from (Elise ID), result. (information retrieved from a single Elise)