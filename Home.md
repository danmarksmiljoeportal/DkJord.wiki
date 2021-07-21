# Purpose and Reading Guide

DKJord collects and distributes information about soil contamination in Denmark. The information is retrieved from Denmark's 5 regions, who collect the original data, and is distributed both via individual parcel reports as well as by exposing a REST endpoint, where stakeholders can retrieve data. Besides the REST endpoint, DKJord also offers a simple web site where users can see the soil contamination report for any Parcel in Denmark. [Click here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Soil-Contamination-Report) to read more. Status declarations from locations are further presented via [Danmark Arealinformation](https://arealinformation.miljoeportal.dk/html5/index.html?viewer=distribution). To read more on how this data is transferred, please [click here](https://github.com/danmarksmiljoeportal/DkJord/wiki/DAI-Presentation-of-Status-Declarations).

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger or OpenAPI. You can find links to these below.

### Endpoints
| Environment | Url |Swagger | API Document|
| ----------- | ---------------- |----|---|
| UDV       |  https://dkjord-api.udv.miljoeportal.dk/ | https://dkjord-api.udv.miljoeportal.dk/swagger/ |https://dkjord-api.udv.miljoeportal.dk/openapi |
| TEST        |  https://dkjord-api.test.miljoeportal.dk/ | https://dkjord-api.test.miljoeportal.dk/swagger/ |https://dkjord-api.test.miljoeportal.dk/openapi |
| DEMO        | https://dkjord-api.demo.miljoeportal.dk/ | https://dkjord-api.demo.miljoeportal.dk/swagger/ |https://dkjord-api.demo.miljoeportal.dk/swagger/openapi |
| PROD        | https://dkjord-api.miljoeportal.dk/ | https://dkjord-api.miljoeportal.dk/swagger/ |https://dkjord-api.miljoeportal.dk/swagger/openapi |

If you need information on how to use Swagger, we have added a small guideline [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Swagger---How-To).

If you need information on how to get authorized for using the REST endpoint, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Authentication-and-Authorisation).

If you need information on the necessary roles and rights in order to use methods in the REST service, please click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Roles).

If you need help to get started using the REST API you can download the sample app from [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Sample-App).

For a general overview of what the different error messages mean you can click [here](https://github.com/danmarksmiljoeportal/DkJord/wiki/Errors).