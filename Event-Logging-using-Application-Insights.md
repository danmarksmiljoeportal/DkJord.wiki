All events logs are sent to the ["Danmarks Miljøportals Brugervendte Hændelseslogning BI Rapport"](https://app.powerbi.com/view?r=eyJrIjoiZDdkNDE4NjYtYjlkZC00ZTYzLTg3OWMtYTFiMWFhYmJhZTA5IiwidCI6IjJhY2RlMmQ0LThkN2UtNDRjYy1hOTlmLTk2ZTAxYjc0MGFjMyIsImMiOjh9&pageName=ReportSection&pageName=ReportSectiondfb337ef2d339eb1e5c4) following the architecture:

![Application Insights Architecture](https://github.com/danmarksmiljoeportal/DkJord/blob/master/ai.png)

### Types of Logging Events

There are 10 types of logging events in the system:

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

### Common Custom Event Dimensions 

Every event will have the following fields as customDimensions:
+ Timestamp: Time and date of event.
+ Name: Name of event (see list above).
+ DKJord_ServiceType: The type of service.
+ Epic: DevOps Epic.
+ Feature: DevOps Feature.
+ Function: DevOps Function.
+ IsSuccess: Indication of the given call-sequence were a success or not.
+ FailureReason: Given a failure in the call-sequence, an error message is given.
+ System: Always set to 'DKJord'.

### Individual Custom Event Dimensions

Some events also have their own fields:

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