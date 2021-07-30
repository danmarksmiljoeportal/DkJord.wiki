This document will describe the system architecture for Jord. The target of this architecture is the ability to be salable and extensive for deployment and usages, and easier to integrate with any external systems 

## Overview
The high-level architecture

![](https://github.com/danmarksmiljoeportal/DkJord/blob/master/Jord_SolutionArchitecture.png)

## Application Layers

the architecture consists of the following main layers:

#### 1. API
Implement Controllers of Asp.net Core api. In each controller action, MessageDispatcher (using Mediator pattern) will dispatch the command/query messages

* Each controller action corresponds to each command/query to make to reduce DI components as application/business services, each command/query class is as single responsibility

#### 2. Application
This is business core of Jord and implement CommandHandlers and QueryHandler which handle the messages are dispatched from API layer.

This layer will expose commands/queries/view contracts with enough information (fields or properties) to client. Currently, api expose all fields in query model

#### 3. Domain
Implement DDD with basic terms: AggregateRoot, Entity, Identity, ValueObject, repository contracts (interfaces), DomainService (which will do un-natural business of domains)
-  AggregateRoot: is unit data and document entity is stored to DocumentDb
- Each AggregateRoot, DomainService will implement own unit business logic and has real behavior/actions...


#### 4. DataLayer
Implement domain repository contracts with Cosmos database

#### 5. Infrastructure
The infrastructure is the layer containing technology and specific implementations, 
mainly Azure resources and external integrations

#### 6. Function
- Soil report function

#### 7. Databases
- Jord database

### Unit Tests
Write the tests for `Application Layer`, `Domain Layer`

### Integration Tests

We can write tests using `Microsoft.AspNetCore.Mvc.Testing` that look and execute quickly like unit tests but execute almost all layers of our code without the need for any network.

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