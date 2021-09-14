The `Log` table holds a history of activities performed by the Tactical DQ Core. All procedures will create log at least one log entry, often multiple entries. This is also where errors are logged.

## Table Schema

| Column               | Type                         | Usage and Interpretation
|----------------------|------------------------------|-------------------------
| `LogEntryID`           | `int`, Primary Key, identity | Automatically generated unique sequence number for the log entry.
| `LogTimestamp`         | `datetimeoffset(0)` default=`sysdatetimeoffset()` | The date and time the log entry was created
| `LogSource`            | `nvarchar(128)`     nullable | The name of the object that generated the log entry, typically the name of a stored procedure
| `MeasureID`            | `uniqueidentifier`  nullable | If the log entry is related to a specific measure, this relates to the [`Measure` view](Measure-View)
| `MeasurementID`        | `int`               nullable | If the log entry is related to a specific measurement, this relates to the  [`Measurements` table](Measurements-Table)
| `Code`                 | `nvarchar(100)`     nullable | General purpose field. The [`Refresh` procedure](Refresh-Procedure) for example will put the `MeasureCode` (from the [`Measures` view](Measures-View)). When `Error=1`, this is the error code.
| `Error`                | `bit` default=`0`            | Marks the log entry as an error
| `LogMessage`           | `nvarchar(4000)`    nullable | An informative message about the activity. When `Error=1` this is the error message.

## Views

### `ReportLog`

Extends the `Log` table with additional columns:

| Column                       | Type                | Usage and Interpretation
|------------------------------|---------------------|-------------------------
| All columns from `Log` table | - | -
| `MeasureCode`                | `nvarchar(100)`     | If the `MeasureID` is populated, this is the matching column from the [`Measures` view](Measures-View)
| `MeasurementStarted`<br>`MeasurementCompleted`         | `datetimeoffset(0)` | If the `MeasurementID` is populated, these are the matching `TimestampStarted` and `TimestampCompleted` columns from the [`Measurements` table](Measurements-Table)
| `MeasurementDurationSeconds` | `int`               | The difference between `MeasurementStarted` and `MeasurementCompleted` in seconds.

### `ReportLogXML`

An XML formatted version of the `ReportLog` view as follows:

```
<Log>
  <Entry ID="{LogEntryID}">
    <Timestamp>{LogTimestamp}</Timestamp>
    <Source>{LogSource}</Source>
    <MeasureID>{MeasureID}</MeasureID>
    <MeasurementID>{MeasurementID}</MeasurementID>
    <Code>{Code}</Code>
    <Error>{Error}</Error>
    <Message>{LogMessage}</Message>
    <MeasureCode>{Measures.MeasureCode}</MeasureCode>
    <MeasurementStarted>{MeasurementStarted}</MeasurementStarted>
    <MeasurementCompleted>{MeasurementCompleted}</MeasurementCompleted>
    <MeasurementDurationSeconds>{MeasurementDurationSeconds}</MeasurementDurationSeconds>
  </Entry>
  <Entry ID="11216">
    ...
  </Entry>
  ...
</Log>
  ```