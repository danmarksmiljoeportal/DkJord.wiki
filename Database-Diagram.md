This page explains all data tables and columns in the DKJord database.
![Database Diagram](https://github.com/danmarksmiljoeportal/DkJord/blob/master/dbdiagram.png)

### Table: [dbo].[BranchGroupCode]
Purpose: Branchekode på lokaliteter<br>
Primary Key(s): PolluctionCause, Location<br>
Description: Kodeværdi 25 - branchekode intern2<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
|[PollutionCauseID_SYS]|uniqueidentifier|No|x|x|Reference to the PollutionCause that the BranchGroupCode is set for|
|[LocationID_SYS]|uniqueidentifier|No||x|Reference to the location that this record belongs to|
|[BranchGroupCodeValue]|char(10)|No|x|x|Options to set for the stated CodeType; e.g. "52.00.00 - Detailhandel undtagen med biler mv.; reparationsvirksomhed", "01.00.00 - Landbrug, jagt mv.", "51.00.00 - Engroshandel og agenturhandel undtagen med biler mv."|
|[BranchGroupCodeType]|int|No||x|Hardcoded to "25", which refers to "Branchekode [Intern-2]"|
|[CreatedDate]|datetime|No|||Date that this record was created|
|[CreatedUser]|varchar(300)|No|||Username of the user who created this record|
|[CreatedUAK]|varchar(300)|No|||Unique account key (typically email) of the user who created this record|
|[ModifiedDate]|datetime|No|||Date that this record was last modified|
|[ModifiedUser]|varchar(300)|No|||Username of the user who last modified this record|
|[ModifiedUAK]|varchar(300)|No|||Unique account key (typically email) of the user who last modified this record|

### Table: [dbo].[CodeTypes]
Purpose: Kodetyper<br>
Primary Key(s): CodeType<br>
Description: Kodetyper til hhv. Standat og interne kodetyper<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[CodeValues]
Purpose: Kodeværdier<br>
Primary Key(s): Codetype, CodeValue<br>
Description: Kodeværdier for kodetyper i CodeTypes tabel<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[CurrentTargetArea]
Purpose: Indsatsområder (standat 208)<br>
Primary Key(s): Location<br>
Description: Sammenhæng mellem lokalitet og indsatsområder (Standat 208)<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[Location]
Purpose: Lokaliteter<br>
Primary Key(s): Location<br>
Description: Forureningsstatus og stamdata på lokaliteten<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[LocationTheme]
Purpose: Lokalitetstema<br>
Primary Key(s): ThemeCode<br>
Description: Forureningsstatus stamdatatabel<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[LocationXGeometryHistory]
Purpose: Lokalitets polygoner<br>
Primary Key(s): Location<br>
Description: Lokalitetens nuværende og historiske geometri<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[LocationXPollutantComponent]
Purpose: Lokationers aktive stoffer<br>
Primary Key(s): Location, Pollutant<br>
Description: Laver relationen imellem lokalitet og indmeldte stoffer på denne<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[Parcel]
Purpose: Matrikler<br>
Primary Key(s): CadastralDistrictIdentifier,LandParcelIdentifier<br>
Description: Viser forureningstatus på matrikler ud fra ejerlav og matrikkel nummer<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[ParcelHistory]
Purpose: Matrikelhistorik<br>
Primary Key(s): Parcel<br>
Description: Indeholder matriklens historik; ny tabel så derfor begrænset indhold<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[ParcelXStatusDeclaration]
Purpose: Matriklers statusdeklarationer<br>
Primary Key(s): Parcel, StatusDeclaration<br>
Description: Viser relationen til de forureningsflader der har bestemt matriklens forureningsstatus<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[PlannedAction]
Purpose: Planlagt indsats (Standat 341)<br>
Primary Key(s): Location, plannedaction<br>
Description: Viser hvilke planlagte indsatser (standat 341) der på en lokalitet<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[PollutantComponent]
Purpose: Forureningskomponent (standat 19)<br>
Primary Key(s): Pollutant, contaminatedmedia<br>
Description: Viser registrerede forurerningskomponenter (Standat 19) og deres medier (Standat 158)<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[PollutionActivityCode]
Purpose: Aktivitetstyper (standat 342)<br>
Primary Key(s): PollutionCause, location<br>
Description: Viser registrerede aktiviteter på en lokalitet ud fra branche<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[PollutionCause]
Purpose: Brancher (Aktivitetstyper intern 1)<br>
Primary Key(s): PollutionCause, location<br>
Description: Viser registrerede brancher på en lokaltitet<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[Project]
Purpose: Projekter<br>
Primary Key(s): Project,Location<br>
Description: Viser projekter på en lokalitet<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[ProjectCode]
Purpose: Projektkoder<br>
Primary Key(s): Project<br>
Description: Viser Indsatsområder (standat 208), Lovgrundlag (Standat 113) og Betaler (Standat 148) for et projekt<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[ProjectPhase]
Purpose: Projektfaser (standat 149)<br>
Primary Key(s): Projectphase, Project<br>
Description: Viser projektfaser på et projekt<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[ProjectPhaseXGeometry]
Purpose: Projektfaser objekter på DAI<br>
Primary Key(s): Geometri, Daitheme, projectfase,daifeatureid<br>
Description: Gemmer objectID (Ikke polygoner) fra dais thema dkjord_projektfaser i dkjord<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[ProjectPhaseXPollutantComponent]
Purpose: Sammenhæng mellem projektfase og forurerningskomponent<br>
Primary Key(s): Projectphase, Pollutantcomponent<br>
Description: Sammenhæng mellem projektfaser og forureningskomponenter<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[Regions]
Purpose: Regioner<br>
Primary Key(s): Region<br>
Description: Liste over danske Regioner<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[Section8Authorization]
Purpose: §8 tilladelser <br>
Primary Key(s): Section8Authorization,Location<br>
Description: Viser §8 tilladelser samt deres arealet anvendelse (standat 115) og baggrund for status for forurenet arealer (standat 116)<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[StatusDeclaration]
Purpose: Statusangivelser<br>
Primary Key(s): Statusdeclarition, location<br>
Description: Viser statusangivelser samt nuancering ved V2<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[StatusDeclarationCode]
Purpose: Viser statusangivelser ud fra standat koder<br>
Primary Key(s): Codetype, CodeValue<br>
Description: Viser statusangivelser udfra status for forurenet område (standat 159), Baggrund for status for forurenet arealer (standat 116), Betaler (standat 148)<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[StatusDeclarationXGeometry]
Purpose: Statusangivelser objecter på DAI<br>
Primary Key(s): Geometri, Daitheme,Statusdeclarition,daifeatureid<br>
Description: Gemmer obejctID (Ikke polygoner) fra dais thema dkjord_v1, dkjord_v2, dkjord_efk, dkjord_ufk<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[Treatment]
Purpose: Viser behandlinger i projektfaser<br>
Primary Key(s): treatment, projektfase<br>
Description: Viser Deponering-Rensning (standat 152), Rensemetode (standat 153) og Monitering (standat 157) i en given projekfase<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |

### Table: [dbo].[UseCode]
Purpose: Arealets anvendelse [00115]<br>
Primary Key(s): Location, codevalue<br>
Description: Viser Arealets anvendelse (standat 115) for lokaliteter<br>
| Column  | Type | Nullable | IsPK | IsFK | Description |
|--|--|--|--|--|--|
| | | | | | |
| | | | | | |
