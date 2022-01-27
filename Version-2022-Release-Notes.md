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
With the move of write methods to REST it was also possible to update security in a number of ways:
* Update the REST API to use Oauth.
* Force 3rd party systems to connect to endpoint using Codeflow integrated with DMP Identity and Access Management system.
* All REST authorization is done using roles of the DMP Identity and Access Management system.
* Update the Web App to run TLS 1.2 or higher for dkjord-api.

# Split up methods for Location and Parcel
In prior versions, there were a lot of weaknesses in the way that DKjord handled Parcels:
* Parcels were child objects of Location. As Parcels can actually belong to more than one Location, this created an inconsistency in the data model and potentially unclean data, given that all locations related to a changed Parcel were not updated at the same time.
* Nuance value was not stamped onto the Parcel, so the responsibility of analyzing the correct value fell onto viewers analyzing maps with overlays showing soil pollution.
* Extracts of parcels were offered to two parties (SDFE and ENET) using a very complex, performance-heavy and inefficient async process, that also delivered data in a format that was hard to analyze.
* The analysis and conclusions for Parcel Pollution and Nuance status was not clearly done by the Regions, but fell indirectly unto DMP and its data consumers rather than placing governance and timestamping of this with the Regions.

To manage these problems, the following extensive changes were done:
* Parcel Update was excluded from Location methods
** P
