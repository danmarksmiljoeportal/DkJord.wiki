The Soil Contamination Report (a.k.a. "Jordforureningsattest") is a web site that offers access to soil contamination information on any Parcel registered in DKJord.

In order to generate a report, you need to insert parcel information into a fixed URL format as shown below.

| Environment | Url format | Url example | 
| ----------- | ---------------- |----|
| UDV       |  https://jordrapport.udv.miljoeportal.dk/?elav={elav}&matrnr={matrnr} | https://jordrapport.udv.miljoeportal.dk/?elav=2001452&matrnr=69ck |
| TEST        |  https://jordrapport.test.miljoeportal.dk/?elav={elav}&matrnr={matrnr} | https://jordrapport.test.miljoeportal.dk/?elav=2001452&matrnr=69ck |
| DEMO        | https://jordrapport.demo.miljoeportal.dk/?elav={elav}&matrnr={matrnr} | https://jordrapport.demo.miljoeportal.dk/?elav=2001452&matrnr=69ck |
| PROD        | https://jordrapport.miljoeportal.dk/?elav={elav}&matrnr={matrnr} | https://jordrapport.miljoeportal.dk/?elav=2001452&matrnr=69ck |

The report consists of several sections that dra upon information from the Parcel and the Locations and Status Declarations (pollution areas) that are the background data that decided a parcel's pollution status. We will go through each section below to explain how the information of the report was derived.

### Section: Indledning
Hardcoded information with description of what data the report shows and how it was generated.

### Section: Der er søgt på følgende matrikel
?? Uses the elav and matrnr values of URL to look up in MKS (endpoint: x) the kommune (municipality), region and ....

### Section: Kort
The text above the map is hardcoded, The map itself is generated through contacting various services:
- The background map is from ....
- The parcel border is extracted from .... based on elav and matrnr values of URL
- The pollution areas shown on the map in the vicinity of the parcel are from ....

### Section: Forureningsstatus
?

### Section: Oplysninger of lokalitet(er)
?

### Section: Forureningskomponenter
?

### Section: Brancheliste
?