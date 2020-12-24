# 1. Introduction
DKJord collects and distributes information about soil contamination in Denmark. The information is retrieved from Denmark's 5 regions, who collect the original data, and is distributed both via individual parcel reports as well as by exposing a REST endpoint, where stakeholders can retrieve data.

# 2. Security and access to the endpoint
In order to communicate with the api, the code has to use the OAUTH codeflow against the endpoint. That means you have to contact DMP for registration on the DMP useradm for both test and production.

You will need the role `DKJordlaes, dkjordvedligehold, DKJordSlet` in order to access the endpoint. 

Please contact Danmarks Miljøportal's support at support@miljoeportal.dk to get a client id and client secret for authorization.

## API urls
| Environment | Url |Swagger | API Document|
| ----------- | ---------------- |----|---|
| TEST        |  https://dkjord-api.test.miljoeportal.dk/ | https://dkjord-api.test.miljoeportal.dk/swagger/ |https://dkjord-api.test.miljoeportal.dk/openapi |
| DEMO        | https://dkjord-api.demo.miljoeportal.dk/ | https://dkjord-api.demo.miljoeportal.dk/swagger/ |https://dkjord-api.demo.miljoeportal.dk/swagger/openapi |
| PROD        | https://dkjord-api.miljoeportal.dk/ | https://dkjord-api.miljoeportal.dk/swagger/ |https://dkjord-api.miljoeportal.dk/swagger/openapi |

