DKJord uses a number of code list when exchanging data via the REST service. When using code lists to describe data objects, it is important that these are in sync between DKJord and the external systems supplying data to DKJord. If code lists get out of sync, then validation will fail, when one system tries to send data with a code value to the other system that both do not understand.

There are two methods in which DKJord and the Regions (who supply data) are or are planning to ensure that code lists are in sync. The first method is manual, meaning that both parties will agree on changes to code lists and ensure updates for them in all systems at the same time. The second method is by ensuring that both parties get their official code lists automatically from the online repository called [Stancode](https://dce.au.dk/en/monitoring/stancode/).

The second method is currently being considered and may be implemented in the coming period. We will update this page to show whether any code list has converted to automatically using Stancode lists. 

For now, though, the only method used to update code lists is manual. The process for manual update entails that the Regions inform DKJord that they have decided to make changes to a specific code list in their systems. The parties agree to the change and its timeplan, and subsequently DKJord runs a change script on its database to apply the agreed upon changes. 

Even if a code list is updated manually, it does not mean that the code list cannot or will not exist in the Stancode repository. Many of the code lists that are used are also officially maintained in Stancode, but DKJord does not use them automatically and there is thus no guarantee, that the Stancode exactly represent the lists that are used in DKJord.

Below, we will give an overview of all the code lists that are used in DKJord as well as the web service methods in which they are used.

|CodeType|Description|#Options|
|-|-|
|||
CodeType	Description
1	Status for forurenede arealer [00159]
2	Arealets anvendelse [00115]
3	Baggrund for status for forurende arealer [00116]
4	Risikogruppe [00114] *
5	Aktivitetstype [Intern-1]
6	Forureningskomponent [00019]
7	Forurenet medie [00158]
8	Årti forureningen er fundet sted [00181] *
9	Indsatsområde [00208]
10	Lovgrundlag [00113]
11	Projektfaser [00149]
12	Pumpning [00150]
13	Deponering-Rensning [00152]
14	Rensemetode [00153]
15	Immobilisering [00154]
16	Foranstaltninger mod afdampning til indeklima [00155]
17	Foranstaltninger mod lossepladsgas [00156]
18	Monitering [00157]
19	Betaler [00148]
20	Nuancering [00339]
21	Analysekrav for områdeklassificerede arealer [00340]
22	Planlagt indsats [00341]
23	Kommunetabel (før kommunalreform)  [00001]
24	Kommunetabel (efter kommunalreform)  [00337]
25	Branchekode [Intern-2]
26	Aktivitetstype  [00342]
27	Stofgruppe [Intern-3]
28	Attest [Intern-4]
29	Indberetningsklar, fejltekster [Intern-5]