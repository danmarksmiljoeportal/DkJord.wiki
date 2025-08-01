# 1. System roles with Identity Provider (BS2)
There are just two possible roles that can be set in the Identity Provider. These two "Identity Provider" (IdP) roles are transformed into two different "System" roles when token is sent to the DKJord API. From version 25.2, the system will be able to just handle the IdP roles and no role transformation is needed before sending token to IdP.

| IdP Role | System Role |
|--|--|
| `miljoe_jordforurening_laes` | `DKJordLaes` |
| `miljoe_jordforurening_reg` | `DKJordVedligehold` <br> `DKJordSlet` |

# 2. Claims in token 
This section contains the claim types and values that access tokens may contain and which the system expects. For roles before role transformation at Identity Provider, please see section 1 above.

| Claim Type | Value examples | Required | Purpose |
|--|--|--|--|
| http://www.miljoeportal.dk/roles | `DKJordLaes`, `DKJordVedligehold`, `DKJordSlet` | Yes ​| (before 25.2) Defines access rights and at least one role is needed |
| http://www.miljoeportal.dk/roles | `miljoe_jordforurening_laes`, `miljoe_jordforurening_reg` | Yes ​| (from 25.2) Defines access rights and at least one role is needed |
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name | 350test ​| Yes | The user that is registered as data creator/editor |
| http://www.miljoeportal.dk/userPrincipalName | michael@rangstrup.com ​| Yes | The user reference (often email) that is registered as data creator/editor |
| http://schemas.xmlsoap.org/claims/RegionsKode | 1081, 1082...| Yes ​| We must know context region always |
| http://schemas.xmlsoap.org/claims/KommuneNummer | 400, ... | No | We need this when user is from Bornholm |

# 2. Roles

(before 25.2)
All roles we have in DkJord: DKJordLaes, DKJordVedligehold, DKJordSlet.

They will be divided into 4 main roles being applied for the api authorization:
- Read: `DKJordLaes`, `DKJordVedligehold`
- Write: `DKJordVedligehold`
- Delete: `DKJordSlet`
- All: `DKJordLaes`, `DKJordVedligehold`, `DKJordSlet`

(from 25.2)
Roles in DKJord:
- miljoe_jordforurening_laes: a role that enables users to read data via the API.
- miljoe_jordforurening_reg: a role that enables users to add, edit and delete data via the API.

# 3. Authorization Rules

|Controller	        |Http Method and Path	                |Authentication Required	|Authorization/Roles Required	|Region Claims Required|
|-----------------------|---------------------------------------|-------------------------------|-------------------------------|----------------------|
|IsAliveController	|GET api/isAlive	                |No	                        | None                           |None                  |
|                       |                                       |                               |                               |                      |			
|ClaimController	|GET api/claims	                        |Yes	                        | None                          |None                  |
|	                |GET api/claims/userInfo	        |Yes	                        | None 	                        |None                  |
|                       |                                       |                               |                               |                      |				
|LocationController	|GET api/locations	                |Yes	                        | `DKJordLaes` or `miljoe_jordforurening_laes`                   |None                  |
|	                |GET api/locations/{locationReference}	|Yes	                        | `DKJordLaes` or `miljoe_jordforurening_laes`	                        |None                  |
|	                |GET api/locations/landfills		|Yes                            | `DKJordLaes` or `miljoe_jordforurening_laes`                        |None                  |     
|                   	|GET api/locations/landfills/activities	|Yes	                        | `DKJordLaes` or `miljoe_jordforurening_laes`	                        |None                  |
|	                |GET api/locations/landfills/pollutants	|Yes	                        | `DKJordLaes` or `miljoe_jordforurening_laes`	                        |None                  |
|                 	|GET api/locations/landfills/pollutioncauses	|Yes	                | `DKJordLaes` or `miljoe_jordforurening_laes`	                        |None                  |
|	                |POST api/locations	                |Yes	                        | `DKJordVedligehold` or `miljoe_jordforurening_reg`                        |Same RegionCode       |
|                     	|PUT api/locations	                |Yes	                        | `DKJordVedligehold` or `miljoe_jordforurening_reg` 	                        |Same RegionCode       |
|               	|DELETE api/locations	                |Yes	                        | `DKJordSlet` or `miljoe_jordforurening_reg` 	                |Same RegionCode       |
|                       |                                       |                               |                               |                      |				
|ParcelsLController	|GET api/parcels	                |Yes	                        | `DKJordLaes` or `miljoe_jordforurening_laes`	                        |None                  |
|                 	|GET api/parcels/histories	        |Yes	                        | `DKJordLaes` or `miljoe_jordforurening_laes`	                        |None                  |
|                     	|POST api/parcels	                |Yes	                        | `DKJordVedligehold` or `miljoe_jordforurening_reg` 	                        |Same RegionCode       |
|	                |DELETE api/parcels	                |Yes	                        | `DKJordSlet` or `miljoe_jordforurening_reg` 	                |Same RegionCode       |
|                       |                                       |                               |                               |                      |								
|SoilContaminationController	|POST api/soilContaminations	|No	                        | None	                        |None                  |
