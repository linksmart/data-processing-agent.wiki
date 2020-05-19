The IoT Agents expose in MQTT and REST its advance and extensible features using their native APIs. The Native APIs are not extensively documented. Here we present a brief documentation of the advance features of the Native APIs.

  

# Processing: Statement API

The processing API is served by the Statement API. This API allows the developer to add processing request named Statements. The core of the statement is the native processes also named  _Statement_ or _Native Statement._ This  _Native_ _Statement_  is dependent on the Processing Engine running in the agent, e.g. an EPL is the  _Native Statement_  if Esper engine is running. Additionally, the statement contains other properties that can be set in the request. Below you can find the documentation of the native java objects of the Statement which can also be used in a REST or MQTT request:

-   [Java Native Statement Documentation](https://nexus.linksmart.eu/repository/iot-agents-site/api.agents/apidocs/eu/linksmart/api/event/types/Statement.html)

  

# Machine Learning Orchestration: CEML API

The machine learning orchestration API is served by the CEML API. This API allows the developer to add an Orchestration request named CEMLs. Below you can find the documentation of the native java objects of the CEML which can also be used in a REST or MQTT request:

-   [Java Native CEML Documentation](https://nexus.linksmart.eu/repository/iot-agents-site/api.agents/apidocs/eu/linksmart/api/event/ceml/CEMLRequest.html)

# I/O: Event API

All event accepted in the agent is internally represented internally by an EventEvelope. Currently, the LinkSmart® supports the OGC SensorThings, and in particular the OGC SensorThings: Observation. Additionally, the agent supports other data types as input (SenML, Raw, etc.). Finally, although the the agent focuses on the OGC SensorThings: Observation, it has a full implementation of the OGC Stack, see below:

### EventEnvelope Inteface

-   [EventEnvelope](https://nexus.linksmart.eu/repository/iot-agents-site/api.agents/apidocs/eu/linksmart/api/event/types/EventEnvelope.html "interface in eu.linksmart.api.event.types")

### OGC Sensor Things

-   [CCIEncoding](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/CCIEncoding.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [CommonControlInfo](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/CommonControlInfo.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [CommonControlInfoDescription](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/CommonControlInfoDescription.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [Datastream](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/Datastream.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [FeatureOfInterest](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/FeatureOfInterest.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [HistoricalLocation](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/HistoricalLocation.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [Location](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/Location.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [Observation](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/Observation.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [ObservedProperty](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/ObservedProperty.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [Sensor](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/Sensor.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")
-   [Thing](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/ogc/sensorthing/Thing.html "interface in eu.linksmart.services.payloads.ogc.sensorthing")

### SenML

-   [Event](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/SenML/Event.html "class in eu.linksmart.services.payloads.SenML")
-   [Event.Measurement](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/SenML/Event.Measurement.html "class in eu.linksmart.services.payloads.SenML")

### Raw

The RawEvent type is an implementation of the EventEnvelope and a Map. The whole object can be used as an event envelope or as a map.

-   [RawEvent](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/eu/linksmart/services/payloads/raw/RawEvent.html "class in eu.linksmart.services.payloads.raw")

### All

-   [List of all classes](https://nexus.linksmart.eu/repository/iot-agents-site/cep.engines/payload/apidocs/allclasses-frame.html)

# Management and Monitoring: Response, Responses, Prediction Objects

All request is request (the explained above) are responded in a Responses which consist of one or several Response which may contain the Resource involved in the Request. Additionally, all usage of the Model (see CEML) response in the Prediction object. Below the description of this objects.

  

-   [Responses](https://nexus.linksmart.eu/repository/iot-agents-site/api.agents/apidocs/eu/linksmart/api/event/types/Responses.html)
-   [Response](https://nexus.linksmart.eu/repository/iot-agents-site/api.agents/apidocs/eu/linksmart/api/event/types/impl/GeneralRequestResponse.html)
-   [Prediction](https://nexus.linksmart.eu/repository/iot-agents-site/api.agents/apidocs/eu/linksmart/api/event/ceml/prediction/Prediction.html)