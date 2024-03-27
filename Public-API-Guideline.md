## Introduction

The Public API endpoint offers a number of public methods that do not require any form of authentication.

Endpoint for different environments:
* TEST: https://jord-public-api.test.miljoeportal.dk/
* DEMO: https://jord-public-api.demo.miljoeportal.dk/
* PROD: https://jord-public-api.miljoeportal.dk/

## Function: Get Parcel Information
Retrieve soil contamination information for specific parcels.

Examples: 
* https://jord-public-api.test.miljoeportal.dk/api/Parcel?locationReference=101-03658
* https://jord-public-api.demo.miljoeportal.dk/api/Parcel?locationReference=101-03658
* https://jord-public-api.miljoeportal.dk/api/Parcel?locationReference=101-03658

Connfiguration:

**Input Object**
| Attribute | Type | Description |
| -- | -- | -- | 
| CadastralDistrictIdentifier| Int | a unique value for a cadastral district. Search value must be exactly the same as data value for object to be returned.  |
| LandParcelIdentifier| String| (a.k.a. matrikelnummer) a unique parcel value within the cadastral district. Search value must be exactly the same as data value for object to be returned. | 
| LocationReference | String | Distinct Reference for a Location. Typical format e.g. {745-00084}. A Location is a Jord-specific term used to refer to a specific area within a Region. Search value must be exactly the same as data value for object to be returned. | 
| RegionCodes| List of Int| An array of Region Codes. Allowed formats are {1081, 1082, 1083, 1084, 1085}.| 
| MunicipalityCodes| List of Int| An array of Municipality Codes. Allowed formats are e.g. {101, 147, 151, 153, ...}. You can find all municipality codes here: https://danmarksadresser.dk/adressedata/kodelister/kommunekodeliste | 
| PollutionStatus| String| Seaches by (as string) values referring to what the pollution status of the location is. E.g. '07' refers to "V1 kortlagt" |
| PollutionNuanceStatus| List of String| Search by values referring to what the pollution nuance status of the parcel is, e.g. {'01'} means you will get any parcel where nuance status is 'F0 Nuanceret'. If you set value to {'01','02'} you will get parcels where nuance status is set to both 'F0 Nuanceret' and 'F1 Nuanceret'. | 
| ModifiedDateFrom| String| Makes sure to just return Parcels where the content of the Parcels were changed after the specified date. This parameter is useful when third parties want to keep the Parcels in DKJord in sync with Parcels in their own database. By using this date filter, they can make sure to just sync Parcels that were changed since last time the service was called. |
| RecalculationDateFrom| String| Allows sorting the results by any of the following enums (referencing the applicable output value): CadastralDistrictIdentifier, LandParcelIdentifier, RegionCode, MunicipalityCode, PollutionStatus, PollutionNuanceStatus |
| SortField| String| The position for Scale Bar, Default None is not attached(None, TopLeft, BottomLeft, TopRight, BottomRight) |
| SortByAscending| Boolean| Combines with the sortField to decide whether the results are returned by sorting or descending order. Set to TRUE for Ascending. Set to FALSE for Descending. | 
| Skip| Int| Results are organized in an indexed order.Using the Skip function, the user can decide from which index to start the search.This parameter combined with the parameter 'take' enables use of paging | 
| Take| Int| Species the number of (max) records to return. This parameter combined with the parameter 'skip' enables use of paging | 

Below is an example of an output object:

```
{
  "items": [
    {
      "id": "cc1e4ef2-9ef6-4ddb-af9e-afda00e2b66f",
      "cadastralDistrictIdentifier": 2005352,
      "landParcelIdentifier": "311",
      "housingStatementIndicator": false,
      "pollutionStatusCodeType": 1,
      "pollutionStatusCodeValue": "13",
      "pollutionNuanceStatus": [
        ""
      ],
      "recalculationDate": "2023-04-04T13:45:25.71",
      "regionCode": 1081,
      "municipalityCode": 851,
      "modifiedDate": "2023-04-04T13:45:26.177",
      "locations": [
        {
          "locationReference": "851-00047",
          "locationName": "Nedlagt svovlsyre og gødningsfabrik, Limfjordsvej"
        }
      ]
    }
  ],
  "total": 1
}
```