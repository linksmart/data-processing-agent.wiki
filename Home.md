# Description

The IoT Learning Agent (LA) is being developed for all kind of store-less data processing, from simple data annotation or aggregation to complex data machine learning techniques. The LA fulfill the task of a LinkSmart® Processor and a bit of a Message Handler (see [LinkSmart® Specification](https://docs.linksmart.eu/pages/viewpage.action?pageId=5570896)), and they are ideal for intelligent on-demand data management or analysis in IoT environments, from edge computing to cloud computing. The LA can be used as edge standalone service or as a computational node in the cloud.

The LA are services that offer Complex-Event Processing as service and Real-time Machine Learning as a service. The agent provides three APIs, the Stream Mining API (**Statement API**), the Learning API (**CEML API**) and the **IO API**. The Statement and CEML APIs are CRUD (_**C**reate_, _**R**ead_, _**U**pdate_, _**D**elete_) and JSON based, while the IO are write-only (for **I**nput) or read-only (for **O**utput). The APIs are implemented as HTTPs RESTful and MQTT. There is a lightweight version of the LA without the learning API, named **Data-Processing Agent** (**DPA**)

  

## Tutorials

-   [Getting Started](https://github.com/linksmart/data-processing-agent/wiki/Getting-Started)
-   [Getting Started Pure Java](https://github.com/linksmart/data-processing-agent/wiki/Getting-Started-Using-Java)
-   [Deployment](https://github.com/linksmart/data-processing-agent/wiki/IoT-Data-Processing-Agent-Deployment)
-   [Case Study - Smart City Application](https://github.com/linksmart/data-processing-agent/wiki/Case-Study---Smart-City-Application)

## APIs

-   [Configuration](https://github.com/linksmart/data-processing-agent/wiki/Configuration)
-   [RESTful API Documentation](https://linksmart.github.io/swagger-ui/dist/?url=https://raw.githubusercontent.com/linksmart/data-processing-agent/master/api-docs.json)
-   MQTT API (to come)
-   [Java native API](https://nexus.linksmart.eu/repository/iot-agents-site/)

## Performance

-   [IoT Data-Processing Agent Results (under revision)](https://github.com/linksmart/data-processing-agent/wiki/IoT-Data-Processing-Agent-Results)

## Advanced

-   [IoT Learning Agent](https://github.com/linksmart/data-processing-agent/wiki/IoT-Learning-Agent)
-   [Advanced APIs](https://github.com/linksmart/data-processing-agent/wiki/Advanced-APIs)
