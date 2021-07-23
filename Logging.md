 **1. Overview** 
All events logs are sent to the Danmarks Miljøportals brugervendte hændelseslogningskomponent following the architecture:



There are 10 types of logging events in the systems:

| Name  | Meaning
|--|--|
|GenerateReport| User attempts to create a report containing soil contamination information of a specific Parcel |
|SearchLocationItems| User tries to get a list of locations|
|UpdateLocation| User tries to update a location|
|CreateLocation| User tries to create a location|
|GetLocationDetail| User tries get a concrete location|
|DeleteLocation| User tries to delete a location|
|SearchParcels| User tries to get a list of parcels|
|SearchParcelHistories| User tries to get a list of parcel histories|
|CreateOrUpdateParcel| User tries to create/update a parcel|
|DeleteParcel| User tries to delete a parcel|

# 2. Event's custom dimensions 
## Base structure: 
Every event will have those field in customDimensions:
+ Timestamp: Time and date of event.
+ Name: Name of event (see list above).
+ DKJord_ServiceType: The type of service.
+ Epic: DevOps Epic.
+ Feature: DevOps Feature.
+ Function: DevOps Function.
* IsSuccess: Indication of the given call-sequence were a success or not.
+ FailureReason: Given a failure in the call-sequence, an error message is given.
+ System: Always set to 'DKJord'.

Then each event will have their own fields which will be list below:

| Event Name | Custom dimensions fields |
|--|--|
|GenerateReport| + Municipality name: municipality name of the Parcel<br><br>+ Region name: region name of the Parcel| 
|SearchLocationItems|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|
|UpdateLocation|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|
|CreateLocation|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|
|GetLocationDetail|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|
|DeleteLocation|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|
|SearchParcels|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|
|SearchParcelHistories|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|
|CreateOrUpdateParcel|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|
|DeleteParcel|+ UserIDMD5: Unique user MD5 hash <br><br>+ User_Organisation: The User organisation|