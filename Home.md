# 1. Introduction
DKJord collects and distributes information about soil contamination in Denmark. The information is retrieved from Denmark's 5 regions, who collect the original data, and is distributed both via individual parcel reports as well as by exposing a REST endpoint, where stakeholders can retrieve data.

# 2. The code (Delete when chapter moved to Getting Started wiki page)
## .net core client with security
Dmp.Jord.Integration.Sample is the .net core client located in the folder of the same name.

It does a full authorization flow (OAuth2) and then calls the api. Remember to look into "2. Security and access to the endpoint" as you would need the client id and secret.

Sample app: https://github.com/danmarksmiljoeportal/DkJord/tree/master/Sample

## How to generate C# API Client from swagger via NSwagStudio
- Download NSwagStudio and document at here: https://github.com/RicoSuter/NSwag/wiki/NSwagStudio
- After installing, using `config.nswag` file in `Dmp.Jord.Integration.Sample.Rest` folder and generate API Client. If the config.nswag file is not latest, you can go to openapi document page (eg. https://dkjord-api.test.miljoeportal.dk/openapi) and download the latest config file.
- If there is any issue with `Required = Newtonsoft.Json.Required.DisallowNull` when trying to generate the code (please refer to https://github.com/RicoSuter/NSwag/issues/1991 ).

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

