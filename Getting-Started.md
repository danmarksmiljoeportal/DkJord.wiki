# 1. Setup
## .net core client with security
Dmp.Jord.Integration.Sample is the .net core client located in the folder of the same name.

It does a full authorization flow (OAuth2) and then calls the api. Please contact Danmarks Miljøportal's support at support@miljoeportal.dk to get a client id and client secret for authorization.

Sample app: https://github.com/danmarksmiljoeportal/DkJord/tree/master/Sample

## How to generate C# API Client from swagger via NSwagStudio
- Download NSwagStudio and document at here: https://github.com/RicoSuter/NSwag/wiki/NSwagStudio
- After installing, using `config.nswag` file in `Dmp.Jord.Integration.Sample.Rest` folder and generate API Client. If the config.nswag file is not latest, you can go to openapi document page (eg. https://dkjord-api.test.miljoeportal.dk/openapi) and download the latest config file.
- If there is any issue with `Required = Newtonsoft.Json.Required.DisallowNull` when trying to generate the code (please refer to https://github.com/RicoSuter/NSwag/issues/1991).

#2. Authentication flow

![](https://github.com/danmarksmiljoeportal/DkJord/blob/master/auth%20flow.PNG)
