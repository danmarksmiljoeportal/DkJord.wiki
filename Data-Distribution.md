Jord offers distribution tables that extract data from the main database and expose these in a simplified model to data consumers. These data consumers are e.g. geoserver (exposing the data as wfs/wms as well as "data banks" that offer ease access to large datasets). Below, we will explain each distribution table offered, where each column in each distribution table gets its data from, as well as how this data is consumed (especially how the geoserver filters the data for different themes).

## Distribution Table: [Lokaliteter]

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| Id | int| hardcoded as 0 |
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
| Lokalitetensstoffer| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[PollutantComponent].[PollutantComponentCodeValue] -- STRING_AGG(cast(cv.Description as nvarchar(max)), ';') |
| Lokalitetsindsatsomrader| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[CurrentTargetArea].[CodeValue] -- STRING_AGG(cast(cv.Description as nvarchar(max)), ';') |

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | View_Lokaliteter  |  |

### Query Details: 
Extract locations from Jord to the distribution database in Arealdata

## Distribution Table: [V1Flader]
We extract one record for each StatusDeclarationXGeometry.Shape where the PollutionStatusCode from StatusDeclaration is 07 (STD00159_V1).

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| Regionsnavn| nvarchar(128)| [dbo].[Regions].[RegionName] |
| Lokalitetsnr| nvarchar(9)| [dbo].[Location].[LocationReference] |
| SenesteInddateringsdato| datetime2(7)| [dbo].[StatusDeclarationXGeometry].[ModifiedDate] -- CAST(StatusDeclarationXGeometry.ModifiedDate as datetime2(7)) |
| Fladegeometri| geometry| [dbo].[StatusDeclarationXGeometry].[Shape] -- (geometry::STGeomFromText(sdx.Shape.STAsText(),0)) |
| Nuanceringsstatus| nvarchar(64)| harcoded as NULL |
| Kortlaegningsdato| datetime| [dbo].[StatusDeclaration].[PollutionIdentificationDate] |
| Lokalitetsejerlavkode| datetime| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsejerlavkode| int| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsadresse| nvarchar(2000)| [dbo].[Location].[LocationDescriptionText] |
| Lokalitetsmatrikler| nvarchar(max)| [dbo].[Parcel].[LandParcelIdentifier] |
| Lokalitetsforureningstatus| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[Location].[PollutionStatusCodeValue]|

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | View_V1Flader| ? |

## Distribution Table: [V2Flader]
We extract one record for each StatusDeclarationXGeometry.Shape where the PollutionStatusCode from StatusDeclaration is 08 (STD00159_V2).

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| Regionsnavn| nvarchar(128)| [dbo].[Regions].[RegionName] |
| Lokalitetsnr| nvarchar(9)| [dbo].[Location].[LocationReference] |
| SenesteInddateringsdato| datetime2(7)| [dbo].[StatusDeclarationXGeometry].[ModifiedDate] -- CAST(StatusDeclarationXGeometry.ModifiedDate as datetime2(7)) |
| Fladegeometri| geometry| [dbo].[StatusDeclarationXGeometry].[Shape] -- (geometry::STGeomFromText(sdx.Shape.STAsText(),0)) |
| Nuanceringsstatus| nvarchar(64)| harcoded as NULL |
| Kortlaegningsdato| datetime| [dbo].[StatusDeclaration].[PollutionIdentificationDate] |
| Lokalitetsejerlavkode| datetime| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsejerlavkode| int| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsadresse| nvarchar(2000)| [dbo].[Location].[LocationDescriptionText] |
| Lokalitetsmatrikler| nvarchar(max)| [dbo].[Parcel].[LandParcelIdentifier] |
| Lokalitetsforureningstatus| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[Location].[PollutionStatusCodeValue]|

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | View_V2Flader| ? |

## Distribution Table: [UIKFlader]
We extract one record for each StatusDeclarationXGeometry.Shape where the PollutionStatusCode from StatusDeclaration is 16 (STD00159_UFK).

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| Regionsnavn| nvarchar(128)| [dbo].[Regions].[RegionName] |
| Lokalitetsnr| nvarchar(9)| [dbo].[Location].[LocationReference] |
| SenesteInddateringsdato| datetime2(7)| [dbo].[StatusDeclarationXGeometry].[ModifiedDate] -- CAST(StatusDeclarationXGeometry.ModifiedDate as datetime2(7)) |
| Fladegeometri| geometry| [dbo].[StatusDeclarationXGeometry].[Shape] -- (geometry::STGeomFromText(sdx.Shape.STAsText(),0)) |
| Nuanceringsstatus| nvarchar(64)| harcoded as NULL |
| Kortlaegningsdato| datetime| [dbo].[StatusDeclaration].[PollutionIdentificationDate] |
| Lokalitetsejerlavkode| datetime| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsejerlavkode| int| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsadresse| nvarchar(2000)| [dbo].[Location].[LocationDescriptionText] |
| Lokalitetsmatrikler| nvarchar(max)| [dbo].[Parcel].[LandParcelIdentifier] |
| Lokalitetsforureningstatus| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[Location].[PollutionStatusCodeValue]|

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | View_UIKFlader | Items where Column 'xxx' contains 'xxx' |

## Distribution Table: [UEKFlader]
We extract one record for each StatusDeclarationXGeometry.Shape where the PollutionStatusCode from StatusDeclaration is 17 (STD00159_UEK).

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| Regionsnavn| nvarchar(128)| [dbo].[Regions].[RegionName] |
| Lokalitetsnr| nvarchar(9)| [dbo].[Location].[LocationReference] |
| SenesteInddateringsdato| datetime2(7)| [dbo].[StatusDeclarationXGeometry].[ModifiedDate] -- CAST(StatusDeclarationXGeometry.ModifiedDate as datetime2(7)) |
| Fladegeometri| geometry| [dbo].[StatusDeclarationXGeometry].[Shape] -- (geometry::STGeomFromText(sdx.Shape.STAsText(),0)) |
| Nuanceringsstatus| nvarchar(64)| harcoded as NULL |
| Kortlaegningsdato| datetime| [dbo].[StatusDeclaration].[PollutionIdentificationDate] |
| Lokalitetsejerlavkode| datetime| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsejerlavkode| int| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsadresse| nvarchar(2000)| [dbo].[Location].[LocationDescriptionText] |
| Lokalitetsmatrikler| nvarchar(max)| [dbo].[Parcel].[LandParcelIdentifier] |
| Lokalitetsforureningstatus| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[Location].[PollutionStatusCodeValue]|

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | View_UEKFlader | ? |


## Distribution Table: [LokaliseretFlader]
We extract one record for each StatusDeclarationXGeometry.Shape where the PollutionStatusCode from StatusDeclaration is 12 (STD00159_V0OPR) or 15 (STD00159_V0).

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| Regionsnavn| nvarchar(128)| [dbo].[Regions].[RegionName] |
| Lokalitetsnr| nvarchar(9)| [dbo].[Location].[LocationReference] |
| SenesteInddateringsdato| datetime2(7)| [dbo].[StatusDeclarationXGeometry].[ModifiedDate] -- CAST(StatusDeclarationXGeometry.ModifiedDate as datetime2(7)) |
| Fladegeometri| geometry| [dbo].[StatusDeclarationXGeometry].[Shape] -- (geometry::STGeomFromText(sdx.Shape.STAsText(),0)) |
| Nuanceringsstatus| nvarchar(64)| harcoded as NULL |
| Kortlaegningsdato| datetime| [dbo].[StatusDeclaration].[PollutionIdentificationDate] |
| Lokalitetsejerlavkode| datetime| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsejerlavkode| int| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsadresse| nvarchar(2000)| [dbo].[Location].[LocationDescriptionText] |
| Lokalitetsmatrikler| nvarchar(max)| [dbo].[Parcel].[LandParcelIdentifier] |
| Lokalitetsforureningstatus| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[Location].[PollutionStatusCodeValue]|

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | View_LokaliseretFlader| ? |

## Distribution Table: [NuanceringsFlader]
We extract one record for each StatusDeclarationXGeometry.Shape where the PollutionNuanceCode from StatusDeclaration is 01 (F0) or 02 (F1) or 03 (F2)

### Columns

| Name | Type | Data source | 
| --- | --- | --- |
| Regionsnavn| nvarchar(128)| [dbo].[Regions].[RegionName] |
| Lokalitetsnr| nvarchar(9)| [dbo].[Location].[LocationReference] |
| SenesteInddateringsdato| datetime2(7)| [dbo].[StatusDeclarationXGeometry].[ModifiedDate] -- CAST(StatusDeclarationXGeometry.ModifiedDate as datetime2(7)) |
| Fladegeometri| geometry| [dbo].[StatusDeclarationXGeometry].[Shape] -- (geometry::STGeomFromText(sdx.Shape.STAsText(),0)) |
| Nuanceringsstatus| nvarchar(64)|[dbo].[CodeValues].[Description] based on [dbo].[StatusDeclarationCode].[CodeValue] with [CodeType] = 20 |
| Kortlaegningsdato| datetime| [dbo].[StatusDeclaration].[PollutionIdentificationDate] |
| Lokalitetsejerlavkode| datetime| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsejerlavkode| int| [dbo].[Parcel].[CadastralDistrictIdentifier] |
| Lokalitetsadresse| nvarchar(2000)| [dbo].[Location].[LocationDescriptionText] |
| Lokalitetsmatrikler| nvarchar(max)| [dbo].[Parcel].[LandParcelIdentifier] |
| Lokalitetsforureningstatus| nvarchar(max)| [dbo].[CodeValues].[Description] based on [dbo].[Location].[PollutionStatusCodeValue]|

### Data Consumers

| System | View | Filter |
| --- | --- | --- |
| Geoserver | View_NuanceringsFlader| ? |

