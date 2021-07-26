The database contains tables that log events and historical records. We will go through each of these tables below and explain how they work and what type of data they store. There is no user interface that allows reporting or analyzing these tables, so if you need to extract information you must contact Danmarks Miljøportal, who can then execute queries on the relevant tables.


### TABLE: [dbo].[SYS_DKJordField]
_**No longer in use.** Stores information of columns that over time have been added to the database._
| Column | Description |
|--|--|
|[DKJordFieldID]|Unique identifier of the column|
|[FK_DKJordTableID]|Reference to the table on which the column was added|
|[FieldName]|Name of the column|
|[IsPublic]|Whether the info of the column can be shown on public logs|
|[TimeStamp]|Date and time that the column was added to the database|

### TABLE: [dbo].[SYS_DKJordTable]
_**No longer in use.** Stores information of tables that over time have been added to the database._
| Column | Description |
|--|--|
|[DKJordTableID]|Unique identifier of the table|
|[TableName]|If the info of the table can be shown on public logs|
|[TimeStamp]|Date and time that the table was added to the database|
|[IsPublic]|Whether the info of the table can be shown on public logs|

### TABLE: [dbo].[SYS_ErrorLog]
_Stores ...._
| Column | Description |
|--|--|
|[ErrorLogID]||
|[FK_TransactionLogID]||
|[ErrorCode]||
|[Severity]||
|[Category]||
|[ErrorText]||
|[TimeStamp]||

### TABLE: [dbo].[SYS_ExportJobs]
_Stores ...._
| Column | Description |
|--|--|
|[JobID]||
|[Username]||
|[JobDescription]||
|[JobStatus]||
|[JobStatusTime]||
|[JobStatusText]||
|[JobCreateTime]||
|[ExportFilePath]||
|[ExportFileURL]||
|[TimeStamp]||

### TABLE: [dbo].[SYS_FieldHistory]
_Stores ...._
| Column | Description |
|--|--|
|[FieldHistoryID]||
|[FK_TransactionLogID]||
|[LocationReference]||
|[TimeStamp]||

### TABLE: [dbo].[SYS_FieldHistoryItem]
_Stores ...._
| Column | Description |
|--|--|
|[FieldHistoryItemID]||
|[FK_FieldHistoryID]||
|[FK_DKJordFieldID]||
|[Operation]||
|[SequenceNo]||
|[KeyValue]||
|[ValueFrom]||
|[ValueTo]||
|[TimeStamp]||

### TABLE: [dbo].[SYS_HistoryLog]
_Stores ...._
| Column | Description |
|--|--|
|[HistoryLogID]||
|[LocationReference]||
|[Data]||
|[TimeStamp]||

### TABLE: [dbo].[SYS_PerformanceLog]
_Stores ...._
| Column | Description |
|--|--|
|[PerformanceLogID]||
|[Data]||
|[TotalTime]||
|[DKJordTime]||
|[TimeStamp]||

### TABLE: [dbo].[SYS_PollutionReport]
_Stores ...._
| Column | Description |
|--|--|
|[PollutionReportID]||
|[FK_TransactionLogID]||
|[PdfContent]||
|[CreatedDate]||
|[PdfUrl]||

### TABLE: [dbo].[SYS_ResponseLog]
_Stores ...._
| Column | Description |
|--|--|
|[ResponseLogID]||
|[LocationReference]||
|[Operation]||
|[Data]||
|[TimeStamp]||

### TABLE: [dbo].[SYS_SecurityLog]
_Stores ...._
| Column | Description |
|--|--|
|[SecurityLogID]||
|[UserName]||
|[Type]||
|[Category]||
|[IPAddress]||
|[Description]||
|[TimeStamp]||
 
### TABLE: [dbo].[SYS_TransactionLog]
_Stores ...._
| Column | Description |
|--|--|
|[TransactionLogID]||
|[FK_WebServiceID]||
|[FK_HistoryLogID]||
|[FK_PerformanceLogID]||
|[FK_FieldHistoryID]||
|[UserName]||
|[UniqueAccountKey]||
|[Application]||
|[Type]||
|[Operation]||
|[SearchCriteria]||
|[IPAddress]||
|[RegionCode]||
|[LocationReference]||
|[TimeStamp]||