Jord offers distribution tables that extract data from the main database and expose these in a simplified model to data consumers. These data consumers are e.g. geoserver (exposing the data as wfs/wms as well as "data banks" that offer ease access to large datasets). Below, we will explain each distribution table offered, where each column in each distribution table gets its data from, as well as how this data is consumed (especially how the geoserver filters the data for different themes).

## Distribution Table: [Lokaliteter]

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| Id | [int]| hardcoded as 0 |
| Lokalitetsnr| nvarchar(64)| [dbo].[Location].[LocationReference] |
| Lokalitetsnavn| nvarchar(128)| [dbo].[Location].[LocationName] |
| Regionsnavn| nvarchar(128)| [dbo].[Regions].[RegionName] |
| Kommunenavn| nvarchar(128)| [dbo].[SYS_MunicipalityRegion].[MunicipalityName] |
| LokalitetensSenesteInddateringsdato| datetime| [dbo].[SYS_MunicipalityRegion].[MunicipalityName] |
| Lokalitetetsadresse| nvarchar(max)| [dbo].[Location].[LocationDescriptionText] |
| Lokalitetetsforureningsstatus| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[Location].[PollutionStatusCodeValue] |
| Lokalitetensforureningsflader| nvarchar(max)| [dbo].[StatusDeclarationXGeometry].[Shape] -- STAsText() as nvarchar(max) |
| Lokalitetsejerlavkode| int| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsmatrikler| nvarchar(max)| [dbo].[Parcel].[LandParcelIdentifier] -- STRING_AGG(cast((parcel.LandParcelIdentifier + ',' + codeValue.Description) as nvarchar(max)), ';') |
| Lokalitetensbranche| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[PollutionCause].[PollutionCauseCodeValue] -- STRING_AGG(cast(cv.Description as nvarchar(max)), ';') |
| Lokalitetensaktivitet| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[PollutionActivityCode].[ActivityCodeValue] -- STRING_AGG(cast(cv.Description as nvarchar(max)), ';') |
| Lokalitetensstoffer| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[LocationXPollutantComponent].[PollutantComponentCodeValue] -- STRING_AGG(cast(cv.Description as nvarchar(max)), ';') |
| Lokalitetsindsatsomrader| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[CurrentTargetArea].[CodeValue] -- STRING_AGG(cast(cv.Description as nvarchar(max)), ';') |

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | Theme_V1 | Items where Column 'xxx' contains 'xxx' |
| Geoserver | ... | Items where Column 'xxx' contains 'xxx' |

## Distribution Table: [xxx]

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| ? | ? | ? |

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | Theme_V1 | Items where Column 'xxx' contains 'xxx' |
| Geoserver | ... | Items where Column 'xxx' contains 'xxx' |