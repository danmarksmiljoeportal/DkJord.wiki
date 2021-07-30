This document will describe the system architecture for Jord. The target of this architecture is the ability to be salable and extensive for deployment and usages, and easier to integrate with any external systems 

## Overview
The high-level architecture

![](https://github.com/danmarksmiljoeportal/DkJord/blob/master/Jord_SolutionArchitecture.png)

## Layers

## Security

## Application Settings
This is example for appsettings.json for udv

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "APPINSIGHTS_INSTRUMENTATIONKEY": "",
  "ConnectionStrings": {
    "JordDB": ""
  },
  "identity": {
    "audience": "https://log-in.test.miljoeportal.dk/resources",
    "authority": "https://log-in.test.miljoeportal.dk/runtime/oauth2",
    "authorizeUrl": "https://log-in.test.miljoeportal.dk/runtime/oauth2/authorize.idp",
    "tokenUrl": "https://log-in.test.miljoeportal.dk/runtime/oauth2/token.idp",
    "swaggerClientId": "Jordapiudv-swagger"
  },
  "app": {
    "gisValidationUrl": "https://gsvl-test-validator-fnc.azurewebsites.net/validations?code=xxx",
    "generateReportUrl": "https://jorddev-report-fnc.azurewebsites.net/api/GenerateReport"
  }
}
```