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
| Geoserver | ... | ... |

### Query Details:
```
select
    0 as Id,
    a1.Lokalitetsnr, 
    a1.Lokalitetsnavn, 
    a1.Regionsnavn, 
    a1.Kommunenavn, 
    a1.LokalitetensSenesteInddateringsdato, 
    a1.Lokalitetetsadresse,	
    a1.Lokalitetetsforureningsstatus,
    a2.Lokalitetensforureningsflader,
    a3.Lokalitetsejerlavkode,
    a3.Lokalitetsmatrikler,
    a4.Lokalitetensbranche,
    a5.Lokalitetensaktivitet,
    a6.Lokalitetensstoffer,
    a7.Lokalitetsindsatsomrader
from (
    select distinct
        loc.LocationID_SYS,
        loc.LocationReference as Lokalitetsnr,
        loc.LocationName as Lokalitetsnavn,
        reg.RegionName as Regionsnavn,
        mun.MunicipalityName as Kommunenavn,
        loc.LocationDescriptionText as Lokalitetetsadresse,
        cv.Description as Lokalitetetsforureningsstatus,
        loc.ModifiedDate as LokalitetensSenesteInddateringsdato
    from [Location] loc
        inner join [Regions] reg on loc.RegionCode = reg.RegionCode
        inner join [SYS_MunicipalityRegion] mun on loc.MunicipalityCode = mun.MunicipalityCode
        inner join [CodeValues] cv on loc.PollutionStatusCodeValue = cv.CodeValue and cv.CodeType = 1
        where loc.LocationID_SYS in (select Id from @LocationIds) 
) a1
inner join (
    select 
        sd.LocationID_SYS, 
        STRING_AGG(cast(sdx.Shape.STAsText() as nvarchar(max)), ';') as Lokalitetensforureningsflader
    from [StatusDeclaration] sd
    inner join [StatusDeclarationXGeometry] sdx on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
    where sd.LocationID_SYS in (select Id from @LocationIds) 
    group by sd.LocationID_SYS 
) a2 on a1.LocationID_SYS = a2.LocationID_SYS
inner join (
    select 
        sd.LocationID_SYS, 
        p.CadastralDistrictIdentifier as Lokalitetsejerlavkode,
        STRING_AGG(cast((p.LandParcelIdentifier + ',' + cv.Description) as nvarchar(max)), ';') as Lokalitetsmatrikler
    from [StatusDeclaration] sd
    inner join [ParcelXStatusDeclaration] pxsd on pxsd.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
    inner join [Parcel] p on pxsd.ParcelID_SYS = p.ParcelID_SYS
    inner join [CodeValues] cv on p.PollutionStatusCodeValue = cv.CodeValue and p.PollutionStatusCodeType = cv.CodeType
    where sd.LocationID_SYS in (select Id from @LocationIds) 
    group by sd.LocationID_SYS, p.CadastralDistrictIdentifier
) a3 on a1.LocationID_SYS = a3.LocationID_SYS
inner join (
    select 
        LocationID_SYS, 
        STRING_AGG(cast(cv.Description as nvarchar(max)), ';') as Lokalitetensbranche
    from [PollutionCause] pc
    inner join [CodeValues] cv on pc.PollutionCauseCodeValue = cv.CodeValue and pc.PollutionCauseCodeType = cv.CodeType
    where LocationID_SYS in (select Id from @LocationIds) 
    group by LocationID_SYS 
) a4 on a1.LocationID_SYS = a4.LocationID_SYS
inner join (
    select 
        LocationID_SYS, 
        STRING_AGG(cast(cv.Description as nvarchar(max)), ';') as Lokalitetensaktivitet
    from [PollutionActivityCode] pac
    inner join [CodeValues] cv on pac.ActivityCodeValue = cv.CodeValue and pac.ActivityCodeType = cv.CodeType
    where LocationID_SYS in (select Id from @LocationIds) 
    group by LocationID_SYS 
) a5 on a1.LocationID_SYS = a5.LocationID_SYS
inner join (
    select 
        LocationID_SYS, 
        STRING_AGG(cast(cv.Description as nvarchar(max)), ';') as Lokalitetensstoffer
    from [LocationXPollutantComponent] lxpc
    inner join [dbo].[PollutantComponent] pco on lxpc.PollutantComponentID_SYS = pco.PollutantComponentID_SYS
    inner join [CodeValues] cv on pco.PollutantComponentCodeValue = cv.CodeValue and pco.PollutantComponentCodeType = cv.CodeType
    where LocationID_SYS in (select Id from @LocationIds) 
    group by LocationID_SYS 
) a6 on a1.LocationID_SYS = a6.LocationID_SYS
inner join (
    select
        LocationID_SYS, 
        STRING_AGG(cast(cv.Description as nvarchar(max)), ';') as Lokalitetsindsatsomrader
    from [CurrentTargetArea] cta
    inner join [CodeValues] cv on cta.CodeValue = cv.CodeValue and cta.CodeType = cv.CodeType
    where LocationID_SYS in (select Id from @LocationIds) 
    group by LocationID_SYS 
) a7 on a1.LocationID_SYS = a7.LocationID_SYS
```

## Distribution Table: [V1Flader]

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
| Geoserver | Theme_V1 | Items where Column 'xxx' contains 'xxx' |
| Geoserver | ... | Items where Column 'xxx' contains 'xxx' |

### Query Details
```
select
    r.RegionName as RegionsNavn,
    loc.LocationReference as Lokalitetsnr,  
    CAST(sdx.ModifiedDate as datetime2(7)) as SenesteInddateringsdato, 
    geometry::STGeomFromText(sdx.Shape.STAsText(),0) as Fladegeometri,
    NULL as Nuanceringsstatus,
    sd.PollutionIdentificationDate as Kortlaegningsdato,
    p.CadastralDistrictIdentifier as Lokalitetsejerlavkode,
    loc.LocationDescriptionText as Lokalitetsadresse,
    STRING_AGG(p.LandParcelIdentifier, ';') as Lokalitetsmatrikler,
    cv.Description as Lokalitetsforureningstatus
    from [StatusDeclarationXGeometry] sdx WITH(READPAST)
    inner join [StatusDeclarationCode] sdc WITH(READPAST) on sdc.StatusDeclarationID_SYS = sdx.StatusDeclarationID_SYS and sdc.CodeType = 1 and sdc.CodeValue = '07'
    inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
    inner join [ParcelXStatusDeclaration] pxsd WITH(READPAST) on sdx.StatusDeclarationID_SYS = pxsd.StatusDeclarationID_SYS
    inner join [Parcel] p on pxsd.ParcelID_SYS = p.ParcelID_SYS
    inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
    inner join [Regions] r on loc.RegionCode = r.RegionCode
    inner join [CodeValues] cv on loc.PollutionStatusCodeValue = cv.CodeValue
    where sdx.Shape is not null and cv.CodeType = 1
    group by r.RegionName, loc.LocationReference, CAST(sdx.ModifiedDate as datetime2(7)), sdx.Shape.STAsText(),
    sd.PollutionIdentificationDate, p.CadastralDistrictIdentifier, loc.LocationDescriptionText, cv.Description
```

## Distribution Table: [V2Flader]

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
| Geoserver | Theme_V1 | Items where Column 'xxx' contains 'xxx' |
| Geoserver | ... | Items where Column 'xxx' contains 'xxx' |

### Query Details
```
select
    r.RegionName as RegionsNavn,
    loc.LocationReference as Lokalitetsnr,  
    CAST(sdx.ModifiedDate as datetime2(7)) as SenesteInddateringsdato, 
    geometry::STGeomFromText(sdx.Shape.STAsText(),0) as Fladegeometri,
    NULL as Nuanceringsstatus,
    sd.PollutionIdentificationDate as Kortlaegningsdato,
    p.CadastralDistrictIdentifier as Lokalitetsejerlavkode,
    loc.LocationDescriptionText as Lokalitetsadresse,
    STRING_AGG(p.LandParcelIdentifier, ';') as Lokalitetsmatrikler,
    cv.Description as Lokalitetsforureningstatus
    from [StatusDeclarationXGeometry] sdx WITH(READPAST)
    inner join [StatusDeclarationCode] sdc WITH(READPAST) on sdc.StatusDeclarationID_SYS = sdx.StatusDeclarationID_SYS and sdc.CodeType = 1 and sdc.CodeValue = '08'
    inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
    inner join [ParcelXStatusDeclaration] pxsd WITH(READPAST) on sdx.StatusDeclarationID_SYS = pxsd.StatusDeclarationID_SYS
    inner join [Parcel] p on pxsd.ParcelID_SYS = p.ParcelID_SYS
    inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
    inner join [Regions] r on loc.RegionCode = r.RegionCode
    inner join [CodeValues] cv on loc.PollutionStatusCodeValue = cv.CodeValue
    where sdx.Shape is not null and cv.CodeType = 1
    group by r.RegionName, loc.LocationReference, CAST(sdx.ModifiedDate as datetime2(7)), sdx.Shape.STAsText(),
    sd.PollutionIdentificationDate, p.CadastralDistrictIdentifier, loc.LocationDescriptionText, cv.Description
```

## Distribution Table: [UIKFlader]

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
| Geoserver | Theme_V1 | Items where Column 'xxx' contains 'xxx' |
| Geoserver | ... | Items where Column 'xxx' contains 'xxx' |

### Query Details
```
select
    r.RegionName as RegionsNavn,
    loc.LocationReference as Lokalitetsnr,  
    CAST(sdx.ModifiedDate as datetime2(7)) as SenesteInddateringsdato, 
    geometry::STGeomFromText(sdx.Shape.STAsText(),0) as Fladegeometri,
    NULL as Nuanceringsstatus,
    sd.PollutionIdentificationDate as Kortlaegningsdato,
    p.CadastralDistrictIdentifier as Lokalitetsejerlavkode,
    loc.LocationDescriptionText as Lokalitetsadresse,
    STRING_AGG(p.LandParcelIdentifier, ';') as Lokalitetsmatrikler,
    cv.Description as Lokalitetsforureningstatus
    from [StatusDeclarationXGeometry] sdx WITH(READPAST)
    inner join [StatusDeclarationCode] sdc WITH(READPAST) on sdc.StatusDeclarationID_SYS = sdx.StatusDeclarationID_SYS and sdc.CodeType = 1 and sdc.CodeValue = '16'
    inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
    inner join [ParcelXStatusDeclaration] pxsd WITH(READPAST) on sdx.StatusDeclarationID_SYS = pxsd.StatusDeclarationID_SYS
    inner join [Parcel] p on pxsd.ParcelID_SYS = p.ParcelID_SYS
    inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
    inner join [Regions] r on loc.RegionCode = r.RegionCode
    inner join [CodeValues] cv on loc.PollutionStatusCodeValue = cv.CodeValue
    where sdx.Shape is not null and cv.CodeType = 1
    group by r.RegionName, loc.LocationReference, CAST(sdx.ModifiedDate as datetime2(7)), sdx.Shape.STAsText(),
    sd.PollutionIdentificationDate, p.CadastralDistrictIdentifier, loc.LocationDescriptionText, cv.Description
```

## Distribution Table: [UEKFlader]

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
| Geoserver | Theme_V1 | Items where Column 'xxx' contains 'xxx' |
| Geoserver | ... | Items where Column 'xxx' contains 'xxx' |

### Query Details
```
select
    r.RegionName as RegionsNavn,
    loc.LocationReference as Lokalitetsnr,  
    CAST(sdx.ModifiedDate as datetime2(7)) as SenesteInddateringsdato, 
    geometry::STGeomFromText(sdx.Shape.STAsText(),0) as Fladegeometri,
    NULL as Nuanceringsstatus,
    sd.PollutionIdentificationDate as Kortlaegningsdato,
    p.CadastralDistrictIdentifier as Lokalitetsejerlavkode,
    loc.LocationDescriptionText as Lokalitetsadresse,
    STRING_AGG(p.LandParcelIdentifier, ';') as Lokalitetsmatrikler,
    cv.Description as Lokalitetsforureningstatus
    from [StatusDeclarationXGeometry] sdx WITH(READPAST)
    inner join [StatusDeclarationCode] sdc WITH(READPAST) on sdc.StatusDeclarationID_SYS = sdx.StatusDeclarationID_SYS and sdc.CodeType = 1 and sdc.CodeValue = '17'
    inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
    inner join [ParcelXStatusDeclaration] pxsd WITH(READPAST) on sdx.StatusDeclarationID_SYS = pxsd.StatusDeclarationID_SYS
    inner join [Parcel] p on pxsd.ParcelID_SYS = p.ParcelID_SYS
    inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
    inner join [Regions] r on loc.RegionCode = r.RegionCode
    inner join [CodeValues] cv on loc.PollutionStatusCodeValue = cv.CodeValue
    where sdx.Shape is not null and cv.CodeType = 1
    group by r.RegionName, loc.LocationReference, CAST(sdx.ModifiedDate as datetime2(7)), sdx.Shape.STAsText(),
    sd.PollutionIdentificationDate, p.CadastralDistrictIdentifier, loc.LocationDescriptionText, cv.Description
```

## Distribution Table: [LokaliseretFlader]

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
| Geoserver | Theme_V1 | Items where Column 'xxx' contains 'xxx' |
| Geoserver | ... | Items where Column 'xxx' contains 'xxx' |

### Query Details
```
select
    r.RegionName as RegionsNavn,
    loc.LocationReference as Lokalitetsnr,  
    CAST(sdx.ModifiedDate as datetime2(7)) as SenesteInddateringsdato, 
    geometry::STGeomFromText(sdx.Shape.STAsText(),0) as Fladegeometri,
    NULL as Nuanceringsstatus,
    sd.PollutionIdentificationDate as Kortlaegningsdato,
    p.CadastralDistrictIdentifier as Lokalitetsejerlavkode,
    loc.LocationDescriptionText as Lokalitetsadresse,
    STRING_AGG(p.LandParcelIdentifier, ';') as Lokalitetsmatrikler,
    cv.Description as Lokalitetsforureningstatus
    from [StatusDeclarationXGeometry] sdx WITH(READPAST)
    inner join [StatusDeclarationCode] sdc WITH(READPAST) on sdc.StatusDeclarationID_SYS = sdx.StatusDeclarationID_SYS and sdc.CodeType = 1 and sdc.CodeValue in ('12', '15')
    inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
    inner join [ParcelXStatusDeclaration] pxsd WITH(READPAST) on sdx.StatusDeclarationID_SYS = pxsd.StatusDeclarationID_SYS
    inner join [Parcel] p on pxsd.ParcelID_SYS = p.ParcelID_SYS
    inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
    inner join [Regions] r on loc.RegionCode = r.RegionCode
    inner join [CodeValues] cv on loc.PollutionStatusCodeValue = cv.CodeValue
    where sdx.Shape is not null and cv.CodeType = 1
    group by r.RegionName, loc.LocationReference, CAST(sdx.ModifiedDate as datetime2(7)), sdx.Shape.STAsText(),
    sd.PollutionIdentificationDate, p.CadastralDistrictIdentifier, loc.LocationDescriptionText, cv.Description
```

## Distribution Table: [NuanceringsFlader]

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
| Geoserver | Theme_V1 | Items where Column 'xxx' contains 'xxx' |
| Geoserver | ... | Items where Column 'xxx' contains 'xxx' |

### Query Details
```
select
    r.RegionName as RegionsNavn,
    loc.LocationReference as Lokalitetsnr,  
    CAST(sdx.ModifiedDate as datetime2(7)) as SenesteInddateringsdato, 
    (geometry::STGeomFromText(sdx.Shape.STAsText(),0)) as Fladegeometri,
    cvsdc.Description as Nuanceringsstatus,
    sd.PollutionIdentificationDate as Kortlaegningsdato,
    p.CadastralDistrictIdentifier as Lokalitetsejerlavkode,
    loc.LocationDescriptionText as Lokalitetsadresse,
    STRING_AGG(p.LandParcelIdentifier, ';') as Lokalitetsmatrikler,
    cv.Description as Lokalitetsforureningstatus
--select count(*)
    from [StatusDeclarationXGeometry] sdx WITH(READPAST)
    inner join [StatusDeclarationCode] sdc WITH(READPAST) on sdc.StatusDeclarationID_SYS = sdx.StatusDeclarationID_SYS and sdc.CodeType = 20 and sdc.CodeValue <> '00'
    inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
    inner join [ParcelXStatusDeclaration] pxsd WITH(READPAST) on sdx.StatusDeclarationID_SYS = pxsd.StatusDeclarationID_SYS
    inner join [Parcel] p on pxsd.ParcelID_SYS = p.ParcelID_SYS
    inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
    inner join [Regions] r on loc.RegionCode = r.RegionCode
    inner join [CodeValues] cv on loc.PollutionStatusCodeValue = cv.CodeValue and cv.CodeType = 1 
    inner join [CodeValues] cvsdc on sdc.CodeValue = cvsdc.CodeValue and cvsdc.CodeType = 20
    where sdx.Shape is not null
    group by r.RegionName, loc.LocationReference, CAST(sdx.ModifiedDate as datetime2(7)), sdx.Shape.STAsText(),
    sd.PollutionIdentificationDate, p.CadastralDistrictIdentifier, loc.LocationDescriptionText, cv.Description, sdc.CodeValue, cvsdc.Description
```
