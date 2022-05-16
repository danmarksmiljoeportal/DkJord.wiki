# Purpose and Reading Guide

DKJord collects and distributes information about soil contamination in Denmark. The information is retrieved from Denmark's 5 regions, who collect the original data, and is distributed both via individual parcel reports as well as by exposing a REST endpoint, where stakeholders can retrieve data. Besides the REST endpoint, DKJord also offers a simple web site where users can see the soil contamination report for any Parcel in Denmark. [Click here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Soil-Contamination-Report) to read more. Status declarations from locations are further presented via [Danmark Arealinformation](https://arealinformation.miljoeportal.dk/html5/index.html?viewer=distribution). To read more on how this data is transferred, please [click here](https://github.com/danmarksmiljoeportal/DkJord/wiki/DAI-Presentation-of-Status-Declarations).

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger or OpenAPI. You can find links to these below.

### Endpoints from 22.x
| Environment | Url |Swagger | API Document| Report |
| ----------- | ---------------- |----|---|---|
| UDV       |  https://jord-api.udv.miljoeportal.dk/ | https://jord-api.udv.miljoeportal.dk/swagger/ |https://jord-api.udv.miljoeportal.dk/openapi | https://jord-report.test.miljoeportal.dk/ |
| TEST        |  https://jord-api.test.miljoeportal.dk/ | https://jord-api.test.miljoeportal.dk/swagger/ |https://jord-api.test.miljoeportal.dk/openapi | https://jord-report.test.miljoeportal.dk/ |

PS: These endpoints apply from version 22.x (appx from end of Q2 2022). Until then the endpoints for the old SOAP and REST services can be found further down on this page.

If you need information on how to use Swagger, we have added a small guideline [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Swagger---How-To).

If you need information on how to get authorized for using the REST endpoint, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Authentication-and-Authorisation).

If you need information on the necessary roles and rights in order to use methods in the REST service, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Roles).

If you need help to get started using the REST API you can download the sample app from [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Sample-App).

For a general overview of what the different error messages mean you can click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Errors).

### Endpoints until version 22.x (until appx Q2 2022)
| Environment | Type | Endpoint |
| ----------- | ---------------- |----|
| UDV | SOAP | https://dkjord.udv.miljoeportal.dk |
| UDV | REST | https://dkjord-api.udv.miljoeportal.dk |
| TEST | SOAP | http://ws-test.dk-jord.dk |
| TEST | REST | https://dkjord-api.test.miljoeportal.dk |
| DEMO | SOAP | http://ws-demo.dk-jord.dk |
| DEMO | REST | https://dkjord-api.demo.miljoeportal.dk |
| PROD | SOAP | http://ws.dk-jord.dk |
| PROD | REST | https://dkjord-api.miljoeportal.dk |