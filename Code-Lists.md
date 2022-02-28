DKJord uses a number of code list when exchanging data via the REST service. When using code lists to describe data objects, it is important that these are in sync between DKJord and the external systems supplying data to DKJord. If code lists get out of sync, then validation will fail, when one system tries to send data with a code value to the other system that both do not understand.

There are two methods in which DKJord and the Regions (who supply data) are or are planning to ensure that code lists are in sync. The first method is manual, meaning that both parties will agree on changes to code lists and ensure updates for them in all systems at the same time. The second method is by ensuring that both parties get their official code lists automatically from the online repository called [Stancode](https://dce.au.dk/en/monitoring/stancode/).

The second method is currently being considered and may be implemented in the coming period. We will update this page to show whether any code list has converted to automatically using Stancode lists. 

For now, though, the only method used to update code lists is manual. The process for manual update entails that the Regions inform DKJord that they have decided to make changes to a specific code list in their systems. The parties agree to the change and its timeplan, and subsequently DKJord runs a change script on its database to apply the agreed upon changes. 

Even if a code list is updated manually, it does not mean that the code list cannot or will not exist in the Stancode repository. Many of the code lists that are used are also officially maintained in Stancode, but DKJord does not use them automatically and there is thus no guarantee, that the Stancode exactly represent the lists that are used in DKJord.

Below, we will give an overview of all the code lists that are used in DKJord as well as the web service methods in which they are used.

| CodeType | Description | No. of options | Option example | Method/Object | Stancode List | Sync Method |
| ----------- | ---------------- | ---- | -------------------------- | --- | --- | --- |
| 1 |Status for forurenede arealer [00159]| 19 | 07: V1 kortlagt<br>08: V2 kortlagt<br>12: Lokaliseret (uafklaret). Oprydning iværksat| Location/[Location]<br>Parcel/[Parcel]<br>Location/[StatusDeclarationCode] || Manual |
| 2 | Arealets anvendelse [00115] | 26 | 10: Sommerhuse<br>17: Fyld- og losseplads<br>04: Kontor- og erhverv | Location/[Section8Authorization] || Manual |
| 3 | Baggrund for status for forurende arealer [00116] | 11 | 00: Ikke oplyst<br>01: Undersøgelse<br>02: Afværgeforanstaltninger |Location/[Section8Authorization]<br>Location/[StatusDeclarationCode] || Manual |
| 4 | Risikogruppe [00114] | 13 | 00: Ikke oplyst<br>03: Recipient påvirkning<br>04: Gaseksplosion |`Unused`|| Manual |
| 5 | Aktivitetstype [Intern-1] | 1298 | 00.01.50: Ubebygget<br>29.22.20: Fremstilling af kraner samt talje- og hejseværker<br>21.25.00: Fremstilling af andre papir- og papvarer i.a.n. | Location/[PollutionCause] || Manual |
| 6 | Forureningskomponent [00019] | 2023 | 9917: PID<br>0006: Støv<br>9186: E.coli | Location/[PollutantComponent] || Manual |
| 7 | Forurenet medie [00158] | 8 | 00: Ikke oplyst<br>01: Jord<br>02: Grundvand | Location/[PollutantComponent] || Manual |
| 8 | Årti forureningen er fundet sted [00181] | 13 | 00: Ikke oplyst<br>01: 1950'erne<br>02: 1960'erne |`Unused`|| Manual |
| 9 | Indsatsområde [00208] | 14 | 01: Bolig<br>02: Børneinstitution<br>03: Offentlig legeplads | Location/[CurrentTargetArea]<br>Location/[ProjectCode] || Manual |
| 10 | Lovgrundlag [00113] | 23 | 01: Depotlovens paragraf 7<br>03: Frivillig oprydning efter affaldsdepotloven.<br>99: Andet | Location/[ProjectCode] || Manual |
| 11 | Projektfaser [00149] | 31 | 08: Afv. etabl., jord<br>07: Afv. etabl., pumpning<br>28: Historisk redegørelse | Location/[ProjectPhase] || Manual |
| 12 | Pumpning [00150] | 5 | 00: Ikke oplyst<br>01: 0-5 år<br>02: 5-10 år | Location/[Treatment] || Manual |
| 13 | Deponering-Rensning [00152] | 25 | 14: Bortkørt jord uden rensning<br>06: Jord renset, ikke opgravet<br>21: Slutdeponeret på ejendom (§19) | Location/[Treatment] || Manual |
| 14 | Rensemetode [00153] | 15 | 00: Ikke oplyst<br>01: Ex site - biologisk<br>02: Ex site - termisk | Location/[Treatment] || Manual |
| 15 | Immobilisering [00154] | 5 | 00: Ikke oplyst<br>01: Befæstning med asfalt eller lign.<br>02: Membran | Location/[Treatment] || Manual |
| 16 | Foranstaltninger mod afdampning til indeklima [00155] | 8 | 00: Ikke oplyst<br>01: Aktiv ventilering<br>02: Passiv ventilering | Location/[Treatment] || Manual |
| 17 | Foranstaltninger mod lossepladsgas [00156] | 9 | 00: Ikke oplyst<br>01: Bygningsmæssige foranstaltninger<br>02: Aktiv ventilering | Location/[Treatment] || Manual |
| 18 | Monitering [00157] | 9 | 00: Ikke oplyst<br>01: Grundvandsforurening<br>02: Recipient | Location/[Treatment] || Manual |
| 19 | Betaler [00148] | 9 | 00: Ikke oplyst<br>01: Amt<br>02: Stat | Location/[ProjectCode] || Manual |
| 20 | Nuancering [00339] | 4 | 00: Ikke oplyst<br>01: F0 Nuanceret<br>02: F1 Nuanceret | Parcel/[Parcel]<br>location/[StatusDeclarationCode] || Manual |
| 21 | Analysekrav for områdeklassificerede arealer [00340] | 3 | 01: Krav om analyser<br>02: Kategori 1<br>03: Kategori 2 |`Unused`|| Manual |
| 22 | Planlagt indsats [00341] | 37 | 06: Tilsyn, kommune<br>19: Monitering, naturlig nedbrydning<br>02: Historisk redegørelse | Location/[PlannedAction] || Manual |
| 23 | Kommunetabel (før kommunalreform)  [00001] | 335 | 679: Ulfborg-Vemb<br>663: Ikast<br>701: Ebeltoft |`Unused`|| Manual |
| 24 | Kommunetabel (efter kommunalreform)  [00337] | 132 | 0849: Jammerbugt<br>0787: Thisted<br>0846: Mariagerfjord |`Unused`|| Manual |
| 25 | Branchekode [Intern-2] | 123 | 95.00.00: Private husholdninger med ansat medhjælp<br>34.00.00: Fremstilling af biler mv.<br>52.00.00: Detailhandel undtagen med biler mv.; reparationsvirksomhed | Location/[BranchGroupCode] || Manual |
| 26 | Aktivitetstype  [00342] | 102 | 085: Diffus forurening, trafik<br>058: Metal, anden anvendelse af<br>095: Uheld | Location/[PollutionActivityCode] || Manual |
| 27 | Stofgruppe [Intern-3] | 1 | 99: No idea |`Unused`|| Manual |
| 28 | Attest [Intern-4] | 99 | 231: Kommunens journalnr. for sagen<br>68: Begrundelse(r):<br>219: Poreluft |`Unused`|| Manual |
| 29 | Indberetningsklar, fejltekster [Intern-5] | 63 | 154: V1 Betaler<br>008: V2 Forureningskomponent på lokalitet<br>151: V1 Lovgrundlag |`Unused`|| Manual |
	