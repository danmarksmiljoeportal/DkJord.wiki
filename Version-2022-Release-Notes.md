Version 2022, also commonly referred to as 22x or ÆØ597, introduced major changes to both the system architecture as well as to the data model and service model towards third party systems. The following release note explains all the main changes of version 2022.

# Move WS-Soap methods to REST service
Before version 2022, methods for the DKjord database were exposed through both a WS-Soap and REST endpoint. The WS-Soap endpoint was mainly used for writing data to the database, while the REST endpoint was used for extracting data from the database. Version 2022 retires the WS-Soap endpoint and moves all methods from it to the REST service.

The following methods were moved from WS-Soap to REST:
* Create location
* Update location
* Delete location
* Is alive
* Generate soil contamination report

# Change DKJord to use OAuth
With the move of write methods to REST it was also possible to update security to Oauth and ensure the following for the REST API:
* Force 3rd party systems to connect to endpoint using Codeflow integrated with DMP Identity and Access Management system