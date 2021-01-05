# 1. Roles
All roles we have in DkJord: DKJordLaes, DKJordVedligehold, DKJordSlet.

They will be divided into 4 main roles being applied for the api authorization:
- Read: `DKJordLaes`, `DKJordVedligehold`
- Write: `DKJordVedligehold`
- Delete: `DKJordSlet`
- All: `DKJordLaes`, `DKJordVedligehold`, `DKJordSlet`

# 2. Authorization Rules

|Controller	        |Http Method and Path	                |Authentication Required	|Authorization/Roles Required	|Region Claims Required|
|-----------------------|---------------------------------------|-------------------------------|-------------------------------|----------------------|
|IsAliveController	|GET api/isAlive	                |No	                        |None	                        |None                  |
|                       |                                       |                               |                               |                      |			
|ClaimController	|GET api/claims	                        |Yes	                        |All	                        |None                  |
|	                |GET api/claims/userInfo	        |Yes	                        |All 	                        |None                  |
|                       |                                       |                               |                               |                      |				
|LocationController	|GET api/locations	                |Yes	                        |Read	                        |None                  |
|	                |GET api/locations/{locationReference}	|Yes	                        |Read	                        |None                  |
|	                |GET api/locations/landfills		|Yes                            |Read	                        |None                  |     
|                   	|GET api/locations/landfills/activities	|Yes	                        |Read	                        |None                  |
|	                |GET api/locations/landfills/pollutants	|Yes	                        |Read	                        |None                  |
|                 	|GET api/locations/landfills/pollutioncauses	|Yes	                |Read	                        |None                  |
|	                |POST api/locations	                |Yes	                        |Write	                        |Same RegionCode       |
|                     	|PUT api/locations	                |Yes	                        |Write	                        |Same RegionCode       |
|               	|DELETE api/locations	                |Yes	                        |Delete	                        |Same RegionCode       |
|                       |                                       |                               |                               |                      |				
|ParcelsLController	|GET api/parcels	                |Yes	                        |Read	                        |None                  |
|                 	|GET api/parcels/histories	        |Yes	                        |Read	                        |None                  |
|                     	|POST api/parcels	                |Yes	                        |Write	                        |Same RegionCode       |
|	                |DELETE api/parcels	                |Yes	                        |Delete	                        |Same RegionCode       |
|                       |                                       |                               |                               |                      |								
|SoilContaminationController	|POST api/soilContaminations	|No	                        |None	                        |None                  |
