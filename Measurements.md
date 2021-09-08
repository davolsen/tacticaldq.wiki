# `Measurements` Table

A record of each measure refresh. Rows are added to this table by the [`Refresh` procedure](Refresh), and used by the `ReportMeasureDetail` View to provide a detailed accounting of case counts. This table should only contain rows of successful refreshes. Refreshes that ended in failure should not be in this table.

| Column | Type | Usage and Interpretation
|--------|------|----
| `MeasurementID` | `int`, Primary Key, identity | Automatically generated unique sequence number for the measurement.
| `MeasureID` | `uniqueidentifier` | Reference to the measure itself. Joins to the `Measures` View
| `TimestampStarted` | `datetimeoffset(0)` default `SYSDATETIMEOFFSET()` | The date and time the measure refresh started.
| `TimestampCompleted` | `datetimeoffset(0)` nullable | The date and time the measure refresh was completed. When this is `NULL`, it means the measure refresh is still in progress, or that the refresh failed but the exception handler failed to delete the row. Because there is no guarantee, this table should not be used to determine which measures are currently being refreshed.