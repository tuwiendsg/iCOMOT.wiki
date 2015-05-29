## rSYBL Messages
Messages used currently by rSYBL are defined in https://github.com/tuwiendsg/rSYBL/tree/master/rSYBL-control-service-pom/rSYBL-cloud-application-dependency-graph/src/main/java/at/ac/tuwien/dsg/csdg/outputProcessing/eventsNotification. We can add later further messages, but this would be the initial request from the rSYBL side. 
### Messages for service customers
Currently we have messages encoded in CustomEvent - these events can be of several types, including UNHEALTHY_SP. 

Message types & attributes:
* CustomEvent: Stage(START,FINISHED,FAILED), Type(NOTIFICATION, ERROR, UNHEALTHY_SP,ELASTICITY_CONTROL), cloudServiceID, targetID, message


### Internal events 
Currently we have ActionPlanEvent & ActionEvent events for describing the generated action plan and respectively for describing each enforced action.

Message types & attributes:
* ActionPlanEvent: Stage(START,FINISHED,FAILED), Type(NOTIFICATION, ERROR, UNHEALTHY_SP,ELASTICITY_CONTROL),serviceID, constraints (list of objects with type constraint), strategies (list of objects with type strategy)
* ActionEvent: Stage(START,FINISHED,FAILED), Type(NOTIFICATION, ERROR, UNHEALTHY_SP,ELASTICITY_CONTROL),serviceID, targetID, actionID

## MELA Messages
### Messages for service customers
add messages structure here
### Internal events 
add messages structure here

## Salsa Messages
### Messages for service customers
add messages structure here
### Internal events 
add messages structure here

## GovOps Messages
### Messages for service customers
add messages structure here
### Internal events 
add messages structure here