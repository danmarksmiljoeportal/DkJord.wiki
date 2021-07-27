The database contains tables that log events and historical records. We will go through each of these tables below and explain how they work and what type of data they store. There is no user interface that allows reporting or analyzing these tables, so if you need to extract information you must contact Danmarks Miljøportal, who can then execute queries on the relevant tables.


### TABLE: [dbo].[SYS_DKJordField]
_**No longer in use.** Stores information of columns that over time have been added to the database._
| Column | Description |
|--|--|
|[DKJordFieldID]|Unique identifier of the record|
|[FK_DKJordTableID]|Reference to the table on which the column was added|
|[FieldName]|Name of the column|
|[IsPublic]|Whether the info of the column can be shown on public logs|
|[TimeStamp]|Date and time that the column was added to the database|

### TABLE: [dbo].[SYS_DKJordTable]
_**No longer in use.** Stores information of tables that over time have been added to the database._
| Column | Description |
|--|--|
|[DKJordTableID]|Unique identifier of the record|
|[TableName]|If the info of the table can be shown on public logs|
|[TimeStamp]|Date and time that the table was added to the database|
|[IsPublic]|Whether the info of the table can be shown on public logs|

### TABLE: [dbo].[SYS_ErrorLog]
_Stores all errors thrown by the system as a consequence of user requests._
| Column | Description |
|--|--|
|[ErrorLogID]|Unique identifier of the record|
|[FK_TransactionLogID]|Reference to the transaction in the transaction log that caused the error|
|[ErrorCode]|A distinct number of the type of error encountered|
|[Severity]|Values from 0 (low) to 3 (high)|
|[Category]|0=System Error; 5=User Error|
|[ErrorText]|The text shown to the user|
|[TimeStamp]|The date and time that the error occurred|

### TABLE: [dbo].[SYS_ExportJobs]
_**No longer in use.** Stores information of export jobs run by users._
| Column | Description |
|--|--|
|[JobID]|Unique identifier of the record|
|[Username]|Username of the user requesting the export job|
|[JobDescription]|The filters used to select data for the export job|
|[JobStatus]|Information of ongoing, success, failure of export job|
|[JobStatusTime]|Datetime of when the status was last extracted from the job|
|[JobStatusText]|Error text if job failed|
|[JobCreateTime]|The date and time that the export job was requested by the user|
|[ExportFilePath]|The location that the export file was placed after completion|
|[ExportFileURL]|The URL where user can retrieve the export file after completion|
|[TimeStamp]|The date and time that the export job started running|

### TABLE: [dbo].[SYS_FieldHistory]
_Stores history of the Location requests that have been run against the web service_
| Column | Description |
|--|--|
|[FieldHistoryID]|Unique identifier of the record|
|[FK_TransactionLogID]|A reference to the related transaction log item|
|[LocationReference]|A reference the the location object that was updated|
|[TimeStamp]|Date and time of when the request took place|

### TABLE: [dbo].[SYS_FieldHistoryItem]
_Stores changes that occurred for individual table columns of affected records for the referenced requests/transactions_
| Column | Description |
|--|--|
|[FieldHistoryItemID]|Unique identifier of the record|
|[FK_FieldHistoryID]|A reference to the request in which this change occurred|
|[FK_DKJordFieldID]|A reference to the database column where a change was made|
|[Operation]|A reference to whether the operation was Create, Read, Update or Delete|
|[SequenceNo]|The sequence of this operation within the transaction|
|[KeyValue]|A reference to the actual database key value|
|[ValueFrom]|The value of the record before request was executed|
|[ValueTo]|The value of the record after request was executed|
|[TimeStamp]|The date and time that the request was executed on the database|

### TABLE: [dbo].[SYS_HistoryLog]
_Stores history of request for soil contamination reports or locations_
| Column | Description |
|--|--|
|[HistoryLogID]|Unique identifier of the record|
|[LocationReference]|When a location is requested, it stores the location's identifier|
|[Data]|Properties of the request|
|[TimeStamp]|The date and time that the request was made|

### TABLE: [dbo].[SYS_PerformanceLog]
_Stores statistics for the performance of extracting data for different requests including that of soil contamination report._
| Column | Description |
|--|--|
|[PerformanceLogID]|Unique identifier of the record|
|[Data]|Details information of how long each step in a request took|
|[TotalTime]|The total time from the user made the request until he received the results|
|[DKJordTime]|The time that server side processing took within DKJord|
|[TimeStamp]|The date and time that the request was made|

### TABLE: [dbo].[SYS_PollutionReport]
_Stores information of the exported soil contamination reports_
| Column | Description |
|--|--|
|[PollutionReportID]|Unique identifier of the record|
|[FK_TransactionLogID]|A reference to the related transaction log item|
|[PdfContent]| The actual PDF of the soil contamination report|
|[CreatedDate]| The date and time that the report was generated |
|[PdfUrl]| Direct download link for the generated PDF |

### TABLE: [dbo].[SYS_ResponseLog]
_Stores ...._
| Column | Description |
|--|--|
|[ResponseLogID]|Unique identifier of the record|
|[LocationReference]||
|[Operation]||
|[Data]||
|[TimeStamp]||

### TABLE: [dbo].[SYS_SecurityLog]
_Stores ...._
| Column | Description |
|--|--|
|[SecurityLogID]|Unique identifier of the record|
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
|[TransactionLogID]|Unique identifier of the record|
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