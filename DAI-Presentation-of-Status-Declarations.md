# How DKJord transfers data to DAI:
DAI (Danmarks Arealinformation) presents status declaration geometries from DKJord which are tagged with nuancering, V1 or V2 soil pollution codes.

Currently, we're using Azure Datafactory to synchronize geometries with these codes; NUANCERING(7), V1(2), V2(3) from DKJord(source) to DAI(destination).

We have 2 pipelines with different configurations. The first one makes sure that everything is cleaned up once a week. The second one synchronises changes closer to real time.

## 1. Weekly pipeline: 
Synchronizes all geometries once a week with 24 hours of timeout and 3 times of retry.

### Source(DKJord):
Get all geometries from database tables such as [ProjectPhaseXGeometry], [StatusDeclarationXGeometry], [LocationXGeometryHistory] and transform them to the output having structure as below:

	[Temakode] [smallint],
	[Temanavn] [nvarchar](128),
	[Objekt_id] [uniqueidentifier],
	[Version_id] [uniqueidentifier],
	[Systid_fra] [datetime2](7),
	[Systid_til] [datetime2](7),
	[Oprettet] [datetime2](7),
	[Oprindkode] [smallint],
	[Oprindelse] [nvarchar](30),
	[Statuskode] [smallint],
	[Status] [nvarchar](30),
	[Off_kode] [smallint],
	[Offentlig] [nvarchar](60),
	[CVR_kode] [int],
	[CVR_navn] [nvarchar](128),
	[Bruger_id] [nvarchar](128),
	[Link] [nvarchar](1024),
	[DraftStatus] [smallint],
	[ListToApprove] [nvarchar](4000),
	[Bemaerkning] [nvarchar](1024),
	[Lokalitet_nr] [nvarchar](9),
	[Standat_kode] [nvarchar](2),
	[Standat_tekst] [nvarchar](128),
	[Shape] [nvarchar](MAX)

#### Query details:

From [ProjectPhaseXGeometry]:

        select 
            lt.ThemeCode as Temakode, 
            lt.[Description] as Temanavn, 
            ppx.ObjectID as Objekt_id, 
            ppx.VersionID as Version_id, 
            CAST(ppx.ModifiedDate as datetime2(7)) as Systid_fra, 
            NULL as Systid_til, 
            CAST(ppx.CreatedDate as datetime2(7)) as Oprettet,
            0 as Oprindkode, 
            N'Ikke udfyldt' as Oprindelse, 
            3 as Statuskode,
            N'Gældende / Vedtaget' as Status,
            1 as Off_kode,
            N'Synlig for alle' as Offentlig,
            r.CVR as CVR_kode,
            r.RegionName as CVR_navn,
            ppx.CreatedUser as Bruger_id,
            NULL as Link, 
            0 as DraftStatus,
            NULL as ListToApprove,
            NULL as Bemaerkning,
            loc.LocationReference as Lokalitet_nr,  
            NULL as Standat_kode,
            NULL as Standat_tekst,
            ppx.Shape.STAsText() as Shape
        from [ProjectPhaseXGeometry] ppx WITH(READPAST)
        inner join [ProjectPhase] pp WITH(READPAST) on ppx.ProjectPhaseID_SYS = pp.ProjectPhaseID_SYS
        inner join [Project] p WITH(READPAST) on pp.ProjectID_SYS = p.ProjectID_SYS
        inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = p.LocationID_SYS
        inner join [LocationTheme] lt on ppx.ThemeID = lt.ID
        inner join [Regions] r on loc.RegionCode = r.RegionCode
        where ppx.Shape is not null and ppx.VersionID is not null and ppx.ThemeID = @themeID

From [LocationXGeometryHistory]:

        select 
            lt.ThemeCode as Temakode, 
            lt.[Description] as Temanavn, 
            sdx.ObjectID as Objekt_id, 
            sdx.VersionID as Version_id, 
            CAST(sdx.ModifiedDate as datetime2(7)) as Systid_fra, 
            CAST(sdx.ArchivedDate as datetime2(7)) as Systid_til, 
            CAST(sdx.CreatedDate as datetime2(7)) as Oprettet,
            0 as Oprindkode, 
            N'Ikke udfyldt' as Oprindelse, 
            3 as Statuskode,
            N'Gældende / Vedtaget' as Status,
            1 as Off_kode,
            N'Synlig for alle' as Offentlig,
            ISNULL(r.CVR, 99999999) as CVR_kode,
            ISNULL(r.RegionName, 'timeout_deletion') as CVR_navn,
            sdx.CreatedUser as Bruger_id,
            NULL as Link,
            0 as DraftStatus,
            NULL as ListToApprove,
            NULL as Bemaerkning,
            sdx.LocationReference COLLATE DATABASE_DEFAULT as Lokalitet_nr,  
            NULL as Standat_kode,
            NULL as Standat_tekst,
            sdx.Shape.STAsText() as Shape
        from [LocationXGeometryHistory] sdx WITH(READPAST)
        inner join [LocationTheme] lt on sdx.ThemeID = lt.ID
        left outer join [Regions] r on sdx.RegionCode = r.RegionCode
        where sdx.Shape is not null and sdx.VersionID is not null and sdx.ThemeID = @themeID

From [StatusDeclarationXGeometry]:

* If theme = NUANCERING

		select 
			lt.ThemeCode as Temakode, 
			lt.[Description] as Temanavn, 
			sdx.ObjectID as Objekt_id, 
			sdx.VersionID as Version_id, 
			CAST(sdx.ModifiedDate as datetime2(7)) as Systid_fra, 
			NULL as Systid_til, 
			CAST(sdx.CreatedDate as datetime2(7)) as Oprettet,
			0 as Oprindkode, 
			N'Ikke udfyldt' as Oprindelse, 
			3 as Statuskode,
			N'Gældende / Vedtaget' as Status,
			1 as Off_kode,
			N'Synlig for alle' as Offentlig,
			r.CVR as CVR_kode,
			r.RegionName as CVR_navn,
			sdx.CreatedUser as Bruger_id,
			NULL as Link,
			0 as DraftStatus,
			NULL as ListToApprove,
			NULL as Bemaerkning,
			loc.LocationReference as Lokalitet_nr,  
			cast(cast(sdc.CodeValue as int) as nvarchar) as Standat_kode,
			cv.Description as Standat_tekst,
			sdx.Shape.STAsText() as Shape
		from [StatusDeclarationXGeometry] sdx WITH(READPAST)
		inner join [StatusDeclarationCode] sdc WITH(READPAST) on sdc.StatusDeclarationID_SYS = sdx.StatusDeclarationID_SYS and sdc.CodeType = 20 and sdc.CodeValue <> '00'
		inner join [CodeValues] cv WITH(READPAST) on cv.CodeType = sdc.CodeType and cv.CodeValue = sdc.CodeValue
		inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
		inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
		inner join [LocationTheme] lt on sdx.ThemeID = lt.ID
		inner join [Regions] r on loc.RegionCode = r.RegionCode
		where sdx.Shape is not null and sdx.VersionID is not null and sdx.ThemeID = @themeID

* If theme = V1 or V2:

		select 
			lt.ThemeCode as Temakode, 
			lt.[Description] as Temanavn, 
			sdx.ObjectID as Objekt_id, 
			sdx.VersionID as Version_id, 
			CAST(sdx.ModifiedDate as datetime2(7)) as Systid_fra, 
			NULL as Systid_til, 
			CAST(sdx.CreatedDate as datetime2(7)) as Oprettet,
			0 as Oprindkode, 
			N'Ikke udfyldt' as Oprindelse, 
			3 as Statuskode,
			N'Gældende / Vedtaget' as Status,
			1 as Off_kode,
			N'Synlig for alle' as Offentlig,
			r.CVR as CVR_kode,
			r.RegionName as CVR_navn,
			sdx.CreatedUser as Bruger_id,
			NULL as Link,
			0 as DraftStatus,
			NULL as ListToApprove,
			NULL as Bemaerkning,
			loc.LocationReference as Lokalitet_nr,  
			NULL as Standat_kode,
			NULL as Standat_tekst,
			sdx.Shape.STAsText() as Shape
		from [StatusDeclarationXGeometry] sdx WITH(READPAST)
		inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
		inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
		inner join [LocationTheme] lt on sdx.ThemeID = lt.ID
		inner join [Regions] r on loc.RegionCode = r.RegionCode
		where sdx.Shape is not null and sdx.VersionID is not null and sdx.ThemeID = @themeID

### Destination (DAI):

DAI's database will have a number of tables corresponding to 3 provided themes (NUANCERING, V1, V2) having the same structure as the outputs' of the source from DKJord. After the data of the source is ready, they will be sunk into DAI's database.

## 2. 15-minute scheduled pipeline: 
Synchronizes every 15 minutes with 10 hours of timeout and 3 times of retry.

### Source(DKJord):

Has the same outputs' structure as the weekly pipeline.

### Query details:

Queries in this pipeline will be limited by `beginDate - 30 minutes` and `endDate` of ModifiedDate. For example, when the pipeline is triggered with `beginDate` as "29/01/2021 10:15 AM" and `endDate` as "29/01/2021 10:30 AM", the actual query will be built for getting all records having ModifiedDate from "29/01/2021 09:45 AM" to "29/01/2021 10:30 AM".

From [ProjectPhaseXGeometry]:

        select 
            lt.ThemeCode as Temakode, 
            lt.[Description] as Temanavn, 
            ppx.ObjectID as Objekt_id, 
            ppx.VersionID as Version_id, 
            CAST(ppx.ModifiedDate as datetime2(7)) as Systid_fra, 
            NULL as Systid_til, 
            CAST(ppx.CreatedDate as datetime2(7)) as Oprettet,
            0 as Oprindkode, 
            N'Ikke udfyldt' as Oprindelse, 
            3 as Statuskode,
            N'Gældende / Vedtaget' as Status,
            1 as Off_kode,
            N'Synlig for alle' as Offentlig,
            r.CVR as CVR_kode,
            r.RegionName as CVR_navn,
            ppx.CreatedUser as Bruger_id,
            NULL as Link, 
            0 as DraftStatus,
            NULL as ListToApprove,
            NULL as Bemaerkning,
            loc.LocationReference as Lokalitet_nr,  
            NULL as Standat_kode,
            NULL as Standat_tekst,
            ppx.Shape.STAsText() as Shape
        from [ProjectPhaseXGeometry] ppx WITH(READPAST)
        inner join [ProjectPhase] pp WITH(READPAST) on ppx.ProjectPhaseID_SYS = pp.ProjectPhaseID_SYS
        inner join [Project] p WITH(READPAST) on pp.ProjectID_SYS = p.ProjectID_SYS
        inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = p.LocationID_SYS
        inner join [LocationTheme] lt on ppx.ThemeID = lt.ID
        inner join [Regions] r on loc.RegionCode = r.RegionCode
        where ppx.Shape is not null and ppx.VersionID is not null and ppx.ThemeID = @themeID and (@beginDate IS NULL OR ppx.ModifiedDate >= DATEADD(minute, -30, @beginDate)) and (@endDate IS NULL OR ppx.ModifiedDate <= @endDate)

From [LocationXGeometryHistory]:

        select 
            lt.ThemeCode as Temakode, 
            lt.[Description] as Temanavn, 
            sdx.ObjectID as Objekt_id, 
            sdx.VersionID as Version_id, 
            CAST(sdx.ModifiedDate as datetime2(7)) as Systid_fra, 
            CAST(sdx.ArchivedDate as datetime2(7)) as Systid_til, 
            CAST(sdx.CreatedDate as datetime2(7)) as Oprettet,
            0 as Oprindkode, 
            N'Ikke udfyldt' as Oprindelse, 
            3 as Statuskode,
            N'Gældende / Vedtaget' as Status,
            1 as Off_kode,
            N'Synlig for alle' as Offentlig,
            ISNULL(r.CVR, 99999999) as CVR_kode,
            ISNULL(r.RegionName, 'timeout_deletion') as CVR_navn,
            sdx.CreatedUser as Bruger_id,
            NULL as Link,
            0 as DraftStatus,
            NULL as ListToApprove,
            NULL as Bemaerkning,
            sdx.LocationReference COLLATE DATABASE_DEFAULT as Lokalitet_nr,  
            NULL as Standat_kode,
            NULL as Standat_tekst,
            sdx.Shape.STAsText() as Shape
        from [LocationXGeometryHistory] sdx WITH(READPAST)
        inner join [LocationTheme] lt on sdx.ThemeID = lt.ID
        left outer join [Regions] r on sdx.RegionCode = r.RegionCode
        where sdx.Shape is not null and sdx.VersionID is not null and sdx.ThemeID = @themeID and 
		(@beginDate IS NULL OR sdx.ArchivedDate >= DATEADD(minute, -30, @beginDate)) and (@endDate IS NULL OR sdx.ArchivedDate <= @endDate)

From [StatusDeclarationXGeometry]:

* If theme = NUANCERING

		select 
			lt.ThemeCode as Temakode, 
			lt.[Description] as Temanavn, 
			sdx.ObjectID as Objekt_id, 
			sdx.VersionID as Version_id, 
			CAST(sdx.ModifiedDate as datetime2(7)) as Systid_fra, 
			NULL as Systid_til, 
			CAST(sdx.CreatedDate as datetime2(7)) as Oprettet,
			0 as Oprindkode, 
			N'Ikke udfyldt' as Oprindelse, 
			3 as Statuskode,
			N'Gældende / Vedtaget' as Status,
			1 as Off_kode,
			N'Synlig for alle' as Offentlig,
			r.CVR as CVR_kode,
			r.RegionName as CVR_navn,
			sdx.CreatedUser as Bruger_id,
			NULL as Link,
			0 as DraftStatus,
			NULL as ListToApprove,
			NULL as Bemaerkning,
			loc.LocationReference as Lokalitet_nr,  
			cast(cast(sdc.CodeValue as int) as nvarchar) as Standat_kode,
			cv.Description as Standat_tekst,
			sdx.Shape.STAsText() as Shape
		from [StatusDeclarationXGeometry] sdx WITH(READPAST)
		inner join [StatusDeclarationCode] sdc WITH(READPAST) on sdc.StatusDeclarationID_SYS = sdx.StatusDeclarationID_SYS and sdc.CodeType = 20 and sdc.CodeValue <> '00'
		inner join [CodeValues] cv WITH(READPAST) on cv.CodeType = sdc.CodeType and cv.CodeValue = sdc.CodeValue
		inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
		inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
		inner join [LocationTheme] lt on sdx.ThemeID = lt.ID
		inner join [Regions] r on loc.RegionCode = r.RegionCode
		where sdx.Shape is not null and sdx.VersionID is not null and sdx.ThemeID = @themeID (@beginDate IS NULL OR sdx.ModifiedDate >= DATEADD(minute, -30, @beginDate)) and (@endDate IS NULL OR sdx.ModifiedDate <= @endDate)

* If theme = V1 or V2:

		select 
			lt.ThemeCode as Temakode, 
			lt.[Description] as Temanavn, 
			sdx.ObjectID as Objekt_id, 
			sdx.VersionID as Version_id, 
			CAST(sdx.ModifiedDate as datetime2(7)) as Systid_fra, 
			NULL as Systid_til, 
			CAST(sdx.CreatedDate as datetime2(7)) as Oprettet,
			0 as Oprindkode, 
			N'Ikke udfyldt' as Oprindelse, 
			3 as Statuskode,
			N'Gældende / Vedtaget' as Status,
			1 as Off_kode,
			N'Synlig for alle' as Offentlig,
			r.CVR as CVR_kode,
			r.RegionName as CVR_navn,
			sdx.CreatedUser as Bruger_id,
			NULL as Link,
			0 as DraftStatus,
			NULL as ListToApprove,
			NULL as Bemaerkning,
			loc.LocationReference as Lokalitet_nr,  
			NULL as Standat_kode,
			NULL as Standat_tekst,
			sdx.Shape.STAsText() as Shape
		from [StatusDeclarationXGeometry] sdx WITH(READPAST)
		inner join [StatusDeclaration] sd WITH(READPAST) on sdx.StatusDeclarationID_SYS = sd.StatusDeclarationID_SYS
		inner join [Location] loc WITH(READPAST) on loc.LocationID_SYS = sd.LocationID_SYS
		inner join [LocationTheme] lt on sdx.ThemeID = lt.ID
		inner join [Regions] r on loc.RegionCode = r.RegionCode
		where sdx.Shape is not null and sdx.VersionID is not null and sdx.ThemeID = @themeID (@beginDate IS NULL OR sdx.ModifiedDate >= DATEADD(minute, -30, @beginDate)) and (@endDate IS NULL OR sdx.ModifiedDate <= @endDate)

### Destination (DAI):

Same as the weekly pipeline.