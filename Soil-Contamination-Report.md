The Soil Contamination Report (a.k.a. "Jordforureningsattest") is a web site that offers access to soil contamination information on any Parcel registered in DKJord.

In order to generate a report, you need to insert parcel information into a fixed URL format as shown below.

| Environment | Url format | Url example | 
| ----------- | ---------------- |----|
| UDV       |  https://jordrapport.udv.miljoeportal.dk/?elav={elav}&matrnr={matrnr} | https://jordrapport.udv.miljoeportal.dk/?elav=2001452&matrnr=69ck |
| TEST        |  https://jordrapport.test.miljoeportal.dk/?elav={elav}&matrnr={matrnr} | https://jordrapport.test.miljoeportal.dk/?elav=2001452&matrnr=69ck |
| DEMO        | https://jordrapport.demo.miljoeportal.dk/?elav={elav}&matrnr={matrnr} | https://jordrapport.demo.miljoeportal.dk/?elav=2001452&matrnr=69ck |
| PROD        | https://jordrapport.miljoeportal.dk/?elav={elav}&matrnr={matrnr} | https://jordrapport.miljoeportal.dk/?elav=2001452&matrnr=69ck |

The report contacts several external services in order to create the final output. If any of the external services are down, the report will fail and show an error messages. The external services being contacted are:
* https://services.datafordeler.dk/Dkskaermkort/topo_skaermkort/1.0.0/wms
* https://api.dataforsyningen.dk/service
* https://arealinformation.test.miljoeportal.dk/gis/services/DAIdb/MapServer/WFSServer

The report consists of several sections that draw upon information from the Parcel and the Locations and Status Declarations (pollution areas) that are the background data that decided a Parcel's pollution status. Status Declarations are extracted in two different ways in the report, depending on the context in which they are to be used:
* _All Status Declarations_ refer to the total array of Status Declarations (and geometries thereof) which are supplied to DKJord from the Regions as part of the Location objects.
* _Relevant Status Declarations_ are subsets of _All Status Declarations_ that Regions have specifically related to a Parcel as being the ones relevant for the final conclusion of the Parcel's Pollution and Nuance Status.
We will go through each section below to explain how the information of the report was derived.

## Section: Indledning
Hardcoded information with description of what data the report shows and how it was generated.

## Section: Der er søgt på følgende matrikel
Shows the parcel's information found with the provided elav and matrnr values of URL: 
- Ejerlavsnavn (Cadastral district name).
- Matrikelnumme (Land parcel identifier).
- Region (Region name).
- Kommune (Municipality name).
- Analysedato (Recalculation date - dd/mm/yyyy).

## Section: Kort
The text above the map is hardcoded. The map itself is generated through contacting various services:
- The background map is from [Datafordeler](https://services.datafordeler.dk/Dkskaermkort/topo_skaermkort/1.0.0/wms).
- The parcel shape is extracted from [Dataforsyningen](https://api.dataforsyningen.dk/service) based on elav and matrnr values of URL
- The pollution areas shown on the map in the vicinity of the parcel are from _All Status Declarations_ (meaning they are **not only** the ones specifically relevant to the Parcel but also others close by) 
- The two map shapes in UI called "Påbud - Aktiv" and "Påbud - længerevarende vilkår" are from the theme OMR_PAABUD in [DAI WFS](https://arealinformation.test.miljoeportal.dk/gis/services/DAIdb/MapServer/WFSServer).

The map image is generated through several steps:
1. The Parcel shape is collected from [Dataforsyningen](https://api.dataforsyningen.dk/service) using the elav and matrnr variables.
2. Using the Shape, the system calculates a Bounding Box that covers an area around the Parcel area, with a little buffering.
3. The Bounding Box is sent to [Datafordeler](https://services.datafordeler.dk/Dkskaermkort/topo_skaermkort/1.0.0/wms) to generate a background image.
4. The Parcel shape (border lines) is converted to an overlay image.
5. We will query the DKJord database to get shapes for all _All Status Declarations_ within the Bounding Box that are tagged to be one of the various relevant statuses ("Udgået Efter Kortlægning", "Udgået Før Kortlægning", "Jordforurening V2", "F0 Nuanceret", "F1 Nuanceret", "F2 Nuanceret", "Jordforurening V1", or "Lokaliseret (uafklaret)".
6. We will query the [DAI WFS](https://arealinformation.test.miljoeportal.dk/gis/services/DAIdb/MapServer/WFSServer) service to get shapes for "Påbud - Aktiv" and "Påbud - længerevarende vilkår" are from the theme OMR_PAABUD.
7. We will convert the shapes from step 5 and 6 above into an image. 
6. We then merge the images from step 3,4 and 7 into the final shown map.

## Section: Forureningsstatus
This section's first sentence looks at data in the database to find out what the pollution status of the Parcel is :
* If the pollution status code of the parcel is not found in the database it will show the text "Matriklen er ikke kortlagt.".
* If the pollution status code of the parcel is STD00159_V0 (15), it will show the text "Lokaliseret (uafklaret).".
* If the pollution status code of the parcel is STD00159_V1 (7), it will show the text "Kortlagt på vidensniveau 1 efter Jordforureningsloven.".
* If the pollution status code of the parcel is STD00159_V2 (8), it will show the text "Kortlagt på vidensniveau 2 efter Jordforureningsloven.".
* If the pollution status code of the parcel is STD00159_V1V2 (13), it will show the text "Kortlagt på vidensniveau 1 og vidensniveau 2 efter Jordforureningsloven.".
* If the pollution status code of the parcel is STD00159_UFK (16), it will show the text "Udgået før kortlægning.".
* If the pollution status code of the parcel is STD00159_UEK (17), it will show the text "Udgået efter kortlægning.".

The second sentence will show the area classification status of the parcel by calling the DAI WFS to check if the Parcel geometry has overlay with any objects in the OMR_KLASSIFICERING theme (which is updated by municipalities directly via DAI):
* If there is no overlay, it will show "Matriklen er ikke omfattet af områdeklassificering".
* If there is overlay and the analysis code of the OMR_KLASSIFICERING object is 7080, it will show "Matriklen er omfattet af områdeklassificering. Matriklen er ikke fritaget for analysepligt ved jordflytning."
* If there is overlay and the analysis code of the OMR_KLASSIFICERING object is 7082 , it will show "Matriklen er omfattet af områdeklassificering. Matriklen er fritaget for analysepligt ved jordflytning, idet jorden kan kategoriseres som uforurenet (kategori 1)."
* If there is overlay and the analysis code of the OMR_KLASSIFICERING object is 7084 , it will show "Matriklen er omfattet af områdeklassificering. Matriklen er fritaget for analysepligt ved jordflytning, idet jorden kan kategoriseres som lettere forurenet (kategori 2)."
* If there is overlay and the analysis code of the OMR_KLASSIFICERING object has other values than the above, it will show "Matriklen er omfattet af områdeklassificering. Ukendt objekt kode: `analysis code`."
* If there is overlay and the analysis code of the OMR_KLASSIFICERING object has more than one value, it will show "Systemet modtager modstridende oplysninger vedrørende eventuel analysefritagelse på den aktuelle matrikel på grund af unøjagtigheder i kortmaterialet. Find kort over den aktuelle matrikel på http://kort.arealinfo.dk// for et overblik vedrørende områdeklassificering."

The third sentence will show the injunction information of the parcel by calling the DAI WFS to check if the Parcel's _Relevant Status Declarations_ have overlay with any objects in the OMR_PAABUD theme (which is updated by municipalities directly via DAI) and which have status on returned object which is "Aktivt påbud" or "Kun længerevarende krav":
* If one or more such objects are found, it will show "Der er på denne matrikel igangværende påbud. Påbuddet er meddelt af kommunen med hjemmel i Jordforureningsloven.".
* If no such objects are found, it will show "Der på denne matrikel ikke igangværende påbud efter jordforureningsloven.".

The last sentence will show "Jordflytninger fra områdeklassificerede og kortlagte arealer skal anmeldes til Kommunen." when the area classification status of the parcel is TRUE and the pollution status code of the parcel is STD00159_V1V2 (13) or STD00159_V2 (8).

## Section: Oplysninger of lokalitet(er)
Takes the context Parcel's _Relevant Status Declarations_ and looks at what Locations these come from. Each Location gets its own table in the section.
Locations are shown by:
- Lokalitetsnummer (Location reference).
- Lokalitetsnavn (Location name).

It will also show all Parcels that !!!!!!!!!!!!!!!
!!!! Each releated location will have its table, the table will show its parcels information. The logic behind the texts shown with the arrows is showing the parcel pollution status code
!!!! They are texts following this format : {CadastralDistrictName}  ", "  {LandParcelIdentifier}

- Other parcels belong to the location and their pollution status if having any.

The table will look like the one below if the location is having other parcels:

|Lokalitetsnummer                  |333-0125                                 |
|:---------------------------------|:----------------------------------------|
|Lokalitetsnavn                    | Albion, Sorø Hegn |
|Yderligere matrikler på lokalitet:                                          |
|Matrikel A, 123ab                 |kortlagt på vidensniveau 2 efter jordforureningsloven.|
|Matrikel B, 123ac                 |kortlagt på vidensniveau 1 efter jordforureningsloven.|
|...                               |...                                                   |

Or the detail table will look like the one below if the location is not having any other parcels:

|Lokalitetsnummer                  |333-0025                                 |
|:---------------------------------|:----------------------------------------|
|Lokalitetsnavn                    |Wolfking, Brdr. Westrup, Sorø Hegn, fyldp|
|Ingen yderligere matrikler på lokalitet                                     |

## Section: Forureningskomponenter
Shows when the pollution status code is STD00159_V1V2 (13) or STD00159_V2 (8).

The hardcoded text above a detail table will be "Der er på lokaliteten fundet følgende stoffer der har givet anledning til kortlægningen som forurenet:".

The detail table will look like the one below if the parcel's location is having pollutant components:

|Konstateret stof|Jord|Grundvand|Recipient|Poreluft|Udeluft|Indeklima|Andet|
|----------------|----|---------|---------|--------|-------|---------|-----|
|Stof A          |Jar |    -    |Jar      |    -   |   -   |     -   |  -  |
|Stof B          |Nej |    -    |Jar      |    -   |   -   |     -   |  -  |
|Stof ...        | -  |    -    |    -    |    -   |   -   |     -   |  -  |

Or the detail table will look like the one below if  the parcel's location is not having any pollutant components:

<table>
    <thead>
        <tr>
            <th>Konstateret stof</th>
            <th>Jord</th>
            <th>Grundvand</th>
            <th>Recipient</th>
            <th>Poreluft</th>
            <th>Udeluft</th>
            <th>Indeklima</th>
            <th>Andet</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=8>Ingen yderligere matrikler på lokalitet</td>
        </tr>
    </tbody>
</table>

## Section: Brancheliste
Shows when the pollution status code is STD00159_V1V2 (13) or STD00159_V1 (7) or STD00159_V2 (8).

The hardcoded text above a detail table will be "Der er registreret nuværende og/eller tidligere følgende erhverv på lokaliteten:".

The branch list table will look like the one below if the parcel location is having branches:

<table>
    <thead style="text-align: left">
        <tr>
            <th>Branche</th>
            <th>Drift periode fra</th>
            <th>Drift periode til</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Renovation, snerydning mv</td>
            <td>1/1/1975</td>
            <td>12/31/1983</td>
        </tr>
        <tr>
            <td>---</td>
            <td>---</td>
            <td>---</td>
        </tr>
    </tbody>
</table>

Or look like the one below if the parcel location is not having any branches:

<table>
    <thead style="text-align: left">
        <tr>
            <th>Branche</th>
            <th>Drift periode fra</th>
            <th>Drift periode til</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=3>Ingen brancher fundet.</td>
        </tr>
    </tbody>
</table>

## Section: Baggrund for status

Shows when the pollution status code is STD00159_UFK (16) or STD00159_UEK (17).

The text above a detail table will be "Matriklen blev vurderet til ikke at være omfattet af kortlægningen da:" if the pollution status code is STD00159_UFK (16) else will be "Matriklen blev vurderet til ikke længere at være omfattet af kortlægningen da:".

The table will look like the one below if the parcel location is having classifications:

|Baggrund for status for forurenede|
|:---------------------------------|
|<li>Classification text 1</li> <li>Classification text 2</li><li>Classification text 3</li><li>...</li>|

Or look like the one below if the parcel location is not having any classifications:

|Baggrund for status for forurenede|
|:---------------------------------|
|Ingen baggrund for status fundet|

## Section: Igangværende påbud – længerevarende vilkår
Shows ongoing injunctions and long-term terms from DAI response if having any.

The detail table will have many sub sections:

### Sub-section: Hjemmel.

Shows legal basis if having any:

|Hjemmel                           |Påbud er meddelt af kommunen med hjemmel i jordforureningslovens {Hjemmel Value} |
|:---------------------------------|:--------------------------------------------------------------------------------|

### Sub-section: Indhold af længerevarende vilkår

If ongoing injunctions and long-term terms is having status "Aktivt påbud".

|Indhold af længerevarende vilkår  |Påbuddet er aktivt, der er endnu ikke fastsat længerevarende vilkår              |
|:---------------------------------|:--------------------------------------------------------------------------------|

If ongoing injunctions and long-term terms is having status "Kun længerevarende krav". The detail content will include statements from the indoor climate, the content, the groundwater and other requirements.

For example:

|Indhold af længerevarende vilkår  |Påbuddet fastsætter længerevarende vilkår til beskyttelse af indeklima, der forsat skal efterleves...|
|:---------------------------------|:----------------------------------------------------------------------------------------------------|

### Sub-section: Kommunens journalnr. for sagen

If the "Journalnr" attribute from the DAI response has a value, it will show its value in the detail table.

For example:

|Kommunens journalnr. for sagen    |{Journalnr value}|
|:---------------------------------|:----------------|

Else there will be a default text as ”Der er ikke oplyst et journalnummer” like the one below.

|Kommunens journalnr. for sagen    |Der er ikke oplyst et journalnummer|
|:---------------------------------|:----------------------------------|

### Sub-section: Dato for påbud
Shows the start date of the injunctions

For example:

|Dato for påbud                    |1/1/1984         |
|:---------------------------------|:----------------|

### Sub-section: Overgået til længerevarende vilkår

Shows the date of being partially over.

If there are a date, it will show its value in the detail table.

For example: 

|Overgået til længerevarende vilkår|1/1/1984         |
|:---------------------------------|:----------------|

Else there will be a default text as "ikke relevant" like the one below.

|Overgået til længerevarende vilkår|ikke relevant    |
|:---------------------------------|:----------------|
