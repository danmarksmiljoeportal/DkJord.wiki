The following SQL views are not used in code but illustrate the object structure of the two main objects managed in the system, namely Location and Parcel.

## Location SQL View

`CREATE OR ALTER VIEW [dbo].[V_Location_Rest]`
`AS`
	`select`
		`l.LocationID_SYS as Id, l.LocationReference, l.LocationName, l.LocationDescriptionText,`
		`l.RegionCode, l.ReadyForReportingIndicator, l.PollutionStatusCodeValue,`

		`l.MunicipalityCode as [AddressAccess.MunicipalityCode],`
		`l.StreetCode as [AddressAccess.StreetCode],`
		`l.StreetBuildingIdentifier as [AddressAccess.StreetBuildingIdentifier],`

		`cta.CodeValue as CurrentTargetAreaCodes,`
		`uc.CodeValue as UseCodes,`

		`pa.PlannedActionID_SYS as [PlannedActions.Id], `
		`pa.CodeValue as [PlannedActions.Code], `
		`pa.PlannedActionEndDateTime as [PlannedActions.PlannedActionEndDateTime],`
		`pc.PollutionCauseID_SYS as [PollutionCauses.Id], `
		`pc.PollutionCauseCodeValue as [PollutionCauses.PollutionCauseCode], `
		`pc.PollutionStartDate as [PollutionCauses.PollutionCauseStartDate],`
		`pc.PollutionEndDate as [PollutionCauses.PollutionCauseEndDate],`
		`pac.ActivityCodeValue as [PollutionCauses.PollutionActivityCodes],`

		`prj.ProjectID_SYS as [Projects.Id],`
		`prj.ProjectIdentifier as [Projects.ProjectNumberIdentifier],`
		`prj.ProjectDescriptionText as [Projects.ProjectDescriptionText],`
		`prj.ProjectEndDate as [Projects.ProjectEndDate],`
		`prj.ProjectStartDate as [Projects.ProjectStartDate],`
		`prjc.CodeValue as [Projects.PayerCode],`
		`prjp.ProjectPhaseID_SYS as [Projects.ProjectPhases.Id],`
		`prjp.ProjectPhaseCodeValue as [Projects.ProjectPhases.ProjectPhaseCode],`
		`prjp.ProjectPhaseEndDate as [Projects.ProjectPhases.ProjectPhaseEndDate],`
		`prjp.ProjectPhaseStartDate as [Projects.ProjectPhases.ProjectPhaseStartDate],`
		`prjcp1.CodeValue as [Projects.ProjectPhases.CurrentTargetAreaCodes],`
		`prjcp2.CodeValue as [Projects.ProjectPhases.LegalFrameworkCode],`
		`pptct.PollutantComponentID_SYS as [Projects.ProjectPhases.PollutantComponentId],`
		`pptct.ContaminatedMediaCodeValue as [Projects.ProjectPhases.PollutantContaminatedMediaCode],`
		`pptct.PollutantComponentCodeValue as [Projects.ProjectPhases.PollutantComponentCode],`
		`pptct.PollutionConcentrationAmount as [Projects.ProjectPhases.PollutionConcentrationAmount],`
		`pptct.PollutionConcentrationUnit as [Projects.ProjectPhases.PollutionConcentrationUnit],`
		`trmt.CodeType as [Projects.ProjectPhases.TreatmentKind],`
		`trmt.CodeValue as [Projects.ProjectPhases.TreatmentCode],`
		`trmt.Comment as [Projects.ProjectPhases.TreatmentCommentText],`
		`trmt.TonnesTreatedQuantity as [Projects.ProjectPhases.TreatmentTonnesTreatedQuantity],`
		`trmt.TreatmentEndDate as [Projects.ProjectPhases.TreatmentEndDate],`
		`trmt.TreatmentStartDate as [Projects.ProjectPhases.TreatmentStartDate],`
		`prjpxg.GeometryID_SYS as [Projects.ProjectPhases.GeometryId],`
		`prjpxg.ObjectId as [Projects.ProjectPhases.GeometryDaiObjectReference],`
		`prjpxg.Shape.ToString() as [Projects.ProjectPhases.GeometryDataText],`
		`prjptheme.ThemeName as [Projects.ProjectPhases.GeometryDaiThemeReference],`

		`s8a.Section8AuthorizationID_SYS as [Section8Authorizations.Id],`
		`s8a.JustificationCodeValue as [Section8Authorizations.JustificationCode],`
		`s8a.UseCodeValue as [Section8Authorizations.UseCode],`
		`s8a.ApplicationDate as [Section8Authorizations.ApplicationDate],`
		`s8a.AreaMeasure as [Section8Authorizations.AreaMeasure],`

		`sd.StatusDeclarationID_SYS as [StatusDeclarations.Id],`
		`sd.PollutionIdentificationDate as [StatusDeclarations.PollutionIdentificationDate],`
		`sd.PollutionQualificationDate as [StatusDeclarations.PollutionQualificationDate],`
		`sd.RequirementForV2StudyDate as [StatusDeclarations.RequirementForV2StudyDate],`
		`sdc1.CodeValue as [StatusDeclarations.PollutionStatusCode],`
		`sdc2.CodeValue as [StatusDeclarations.JustificationCode],`
		`sdc3.CodeValue as [StatusDeclarations.PollutionNuanceStatusCode],`
		`sdxg.GeometryID_SYS as [StatusDeclarations.GeometryId],`
		`sdxg.ObjectID as [StatusDeclarations.GeometryDaiObjectReference],`
		`sdxg.Shape.ToString() as [StatusDeclarations.GeometryDataText],`
		`sdxgtheme.ThemeName as [StatusDeclarations.GeometryDaiThemeReference],`
		`lptct.PollutantComponentID_SYS as [Pollutants.PollutantComponentId],`
		`lptct.ContaminatedMediaCodeValue as [Pollutants.ContaminatedMediaCode],`
		`lptct.PollutantComponentCodeValue as [Pollutants.PollutantComponentCode],`
		`lptct.PollutionConcentrationAmount as [Pollutants.PollutionConcentrationAmount],`
		`lptct.PollutionConcentrationUnit as [Pollutants.PollutionConcentrationUnit],`
		`prcl.ParcelID_SYS as [Parcels.Id],`
		`prcl.PollutionStatusCodeValue as [Parcels.PollutionStatusCodeValue],`
		`prcl.PollutionPartial as [Parcels.PollutionPartialIndicator],`
		`prcl.CadastralDistrictIdentifier as [Parcels.CadastralDistrictIdentifier],`
		`prcl.LandParcelIdentifier as [Parcels.LandParcelIdentifier],`
		`(case when prcl.ParcelID_SYS is not null then 0 else null end) as [Parcels.HousingStatementIndicator],`
		`prcl.PollutionNuanceStatus as [Parcels.PollutionNuanceStatus],`
		`prcl.MunicipalityCode as [Parcels.MunicipalityCode],`
		`prcl.RecalculationDate as [Parcels.RecalculationDate],`
		`prcl.RegionCode as [Parcels.RegionCode]`

	`from [dbo].[Location] l`
	`inner join [dbo].[CurrentTargetArea] cta on l.LocationID_SYS = cta.LocationID_SYS`
	`inner join[dbo].[UseCode] uc on l.LocationID_SYS = uc.LocationID_SYS`
	`inner join [dbo].[PlannedAction] pa on l.LocationID_SYS = pa.LocationID_SYS`
	`inner join [dbo].[PollutionCause] as pc on l.LocationID_SYS = pc.LocationID_SYS`
	`inner join [dbo].[PollutionActivityCode] pac on l.LocationID_SYS = pac.LocationID_SYS and pc.PollutionCauseID_SYS = pac.PollutionCauseID_SYS`
	`inner join [dbo].[Project] prj on l.LocationID_SYS = prj.LocationID_SYS`
	`inner join [dbo].[ProjectCode] prjc on prj.ProjectID_SYS = prjc.ProjectID_SYS and prjc.CodeType = 19`
	`inner join [dbo].[ProjectPhase] prjp on prj.ProjectID_SYS = prjp.ProjectID_SYS`
	`inner join [dbo].[ProjectCode] prjcp1 on prj.ProjectID_SYS = prjcp1.ProjectID_SYS and prjcp1.CodeType = 9`
	`inner join [dbo].[ProjectCode] prjcp2 on prj.ProjectID_SYS = prjcp2.ProjectID_SYS and prjcp2.CodeType = 10`
	`inner join [dbo].[ProjectPhaseXPollutantComponent] ppxpc on prjp.ProjectPhaseID_SYS = ppxpc.ProjectPhaseID_SYS`
	`inner join [dbo].[PollutantComponent] pptct on ppxpc.PollutantComponentID_SYS = pptct.PollutantComponentID_SYS`
	`inner join [dbo].[Treatment] trmt on prjp.ProjectPhaseID_SYS = trmt.ProjectPhaseID_SYS`
	`inner join [dbo].[ProjectPhaseXGeometry] prjpxg on prjp.ProjectPhaseID_SYS = prjpxg.ProjectPhaseID_SYS`
	`inner join [dbo].[LocationTheme] prjptheme on prjpxg.ThemeID = prjptheme.ID`
	`inner join [dbo].[Section8Authorization] s8a on l.LocationID_SYS = s8a.LocationID_SYS`
	`inner join [dbo].[StatusDeclaration] sd on l.LocationID_SYS = sd.LocationID_SYS`
	`inner join [dbo].[StatusDeclarationCode] sdc1 on sd.StatusDeclarationID_SYS = sdc1.StatusDeclarationID_SYS and sdc1.CodeType = 1`
	`inner join [dbo].[StatusDeclarationCode] sdc2 on sd.StatusDeclarationID_SYS = sdc2.StatusDeclarationID_SYS and sdc2.CodeType = 3`
	`inner join [dbo].[StatusDeclarationCode] sdc3 on sd.StatusDeclarationID_SYS = sdc3.StatusDeclarationID_SYS and sdc3.CodeType = 20`
	`inner join [dbo].[StatusDeclarationXGeometry] sdxg on sd.StatusDeclarationID_SYS = sdxg.StatusDeclarationID_SYS`
	`inner join [dbo].[LocationTheme] sdxgtheme on sdxg.ThemeID = sdxgtheme.ID`
	`inner join [dbo].[LocationXPollutantComponent] lxptct on l.LocationID_SYS = lxptct.LocationID_SYS`
	`inner join [dbo].[PollutantComponent] lptct on lxptct.PollutantComponentID_SYS = lptct.PollutantComponentID_SYS`
	`left join [dbo].[ParcelXStatusDeclaration] paxsd on sd.StatusDeclarationID_SYS = paxsd.StatusDeclarationID_SYS`
	`left join [dbo].[Parcel] prcl on paxsd.ParcelID_SYS = prcl.ParcelID_SYS`


## Parcel SQL View
`CREATE OR ALTER VIEW [dbo].[V_Parcel_Rest]
AS
	select 
		pa.ParcelID_SYS as Id,
		pa.CadastralDistrictIdentifier,
		pa.HousingStatemenetIndicator,
		pa.LandParcelIdentifier,
		pa.MunicipalityCode,
		pa.PollutionPartial,
		pa.PollutionStatusCodeType,
		pa.PollutionStatusCodeValue,
		pa.RecalculationDate,
		pa.RegionCode,
		pa.PollutionNuanceStatus,
		pa.ModifiedDate,
		paxsd.ParcelXStatusDeclarationID_SYS as [ParcelXStatusDeclarations.Id],
		paxsd.StatusDeclarationID_SYS as [ParcelXStatusDeclarations.StatusDeclarationId]

	from [dbo].[Parcel] pa
	left join [dbo].[ParcelXStatusDeclaration] paxsd on pa.ParcelID_SYS = paxsd.ParcelID_SYS`