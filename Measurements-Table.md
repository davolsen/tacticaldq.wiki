The `Measurements` table holds a record of each *successful* measure refresh. Rows are added to this table by the [`Refresh` procedure](Refresh-Procedure). Each row in the [`Cases` table](Cases-Table) relates to a row in this table. This and used by various views to provide `ReportMeasureDetail` View to provide a detailed accounting of case counts. This table should only contain rows of successful refreshes. Refreshes that ended in failure should not be in this table.

Each record in the `Measurements` table represents a measure refresh. This is discussed in more detail in the [`Refresh` procedure](Refresh-Procedure).

## Table Schema

| Column | Type | Usage and Interpretation
|--------|------|----
| `MeasurementID` | `int`, Primary Key, identity | Automatically generated unique sequence number for the measurement.
| `MeasureID` | `uniqueidentifier` | Reference to the measure itself. Joins to the `Measures` View
| `CaseColumns` | `nvarchar(1178)` | A concatenated list of the column names that were returned by the measure view, in the format `[Col1],[Col2]...[Coln]`. The order matches the [`Cases.CaseValue1`...`CaseValuen` table columns](Cases-Table)
| `TimestampStarted` | `datetimeoffset(0)` default=`SYSDATETIMEOFFSET()` | The date and time the measure refresh started.
| `TimestampCompleted` | `datetimeoffset(0)` nullable | The date and time the measure refresh was completed. When this is `NULL`, it means the measure refresh is still in progress, or that the refresh failed but the exception handler failed to delete the row. Because there is no guarantee, this table should not be used to determine which measures are currently being refreshed.
| `Published`<br>`Unpublished` | `bit` | Used in the [`ReportCaseLists` view](ReportCaseLists-View) to determine whether a new case list needs to be published. This is marked when the [`Publish` procedure](Publish-Procedure) is called.

## Views

### `ReportMeasurementsDetail` view


Augments the `Measurements` table with statistics from the [`Cases` table](Cases-Table) to provide a view of the changes resulting from a refresh.

| Column | Type | Usage and Interpretation
|--------|------|----
 `MeasurementID     ` | `int              `  | From `Measurements` table
 `MeasureID         ` | `uniqueidentifier `  | From `Measurements` table
 `MeasureCode       ` | `nvarchar(100)`      | Matching column from the [`Measures` view](Measures-View)
 `TimestampStarted  ` | `datetimeoffset)(0)` | From `Measurements` table
 `TimestampCompleted` | `datetimeoffset)(0)` | From `Measurements` table
 `Recency           ` | `bigint           `  | A reverse sequence number starting at `1`, for each Measure, ordered using the `TimestampStarted` column. The most recent measurement for each measure is numbered `1`, the second most recent `2`, and so on.
 `CasesOpening      ` | `int              `  | The count of cases for the measure before refresh. From the [`CasesSummary` function](CasesSummary-Function)
 `CasesResolved     ` | `int              `  | The count of cases that were in the [`Cases` table](Cases-Table) but not the measure view, and therefore considered to be resolved: `CasesOpening - CasesCarried`
 `CasesIdentified   ` | `int              `  | The count of cases that were in the measure view but not the [`Cases` table](Cases-Table), and are therefore new: `CasesClosing - CasesCarried`. Note that reoccurring cases that were not found in a prior refresh, but have been identified again are considered new.
 `CasesCarried      ` | `int              `  | The count of cases that were not affected by the refresh. From the [`CasesSummary` function](CasesSummary-Function)
 `CasesClosing      ` | `int              `  | The count of cases after the refresh. From the [`CasesSummary` function](CasesSummary-Function)
 `CasesChange       ` | `int              `  | The sum of identified and resolved cases `(CasesOpening - CasesCarried) + (CasesClosing - CasesCarried)`. This represents total movements.
 `CasesNetChange    ` | `int              `  | The change in cases: `CasesClosing - CasesOpening`. Positive counts represent more new cases identified than resolved; negative counts represent more cases being resolved than identified.
 
 ### `ReportMeasurementsDaily` view

An aggregated daily view of case count movements. Each row represents a summary of changes for a single day for a single measure.

 | Column | Type | Usage and Interpretation
|--------|------|----
 `MeasureID         ` | `uniqueidentifier `  | The measurement to which this daily summary applies, relates to the [`Measures` view](Measures-View)
 `MeasureCode       ` | `nvarchar(100)`      | Matching column from the [`Measures` view](Measures-View)
 `ReportDateOpening ` | `datetimeoffset)(0)` | The date of the day for this summary record. Always has the time `00:00`
 `ReportDateClosing` | `datetimeoffset)(0)`  | The end period for the day of this summary. This is usually the *following day* at `00:00`. For the most recent record, this will be the current date and time.<br><br>The `ReportDateOpening` and `ReportDateClosing` are the *exclusive* period for the summary.
 `DaysPast           ` | `bigint`            | The number of "days ago" the summary applies to. This is `0` for the current day, `1` for yesterday, and so on.
 `CasesOpening      ` | `int              `  | The count of cases at the start of the day. From the [`CasesSummary` function](CasesSummary-Function)
 `CasesResolved     ` | `int              `  | The count of cases that were deleted from the [`Cases` table](Cases-Table): `CasesOpening - CasesCarried`
 `CasesIdentified   ` | `int              `  | The count of cases that were added to the [`Cases` table](Cases-Table): `CasesClosing - CasesCarried`.
 `CasesCarried      ` | `int              `  | The count of cases that did not change during the day. From the [`CasesSummary` function](CasesSummary-Function)
 `CasesClosing      ` | `int              `  | The count of cases at the end of the day, or for the current day, as at now. From the [`CasesSummary` function](CasesSummary-Function)
 `CasesChange       ` | `int              `  | The sum of all identified and resolved cases `(CasesOpening - CasesCarried) + (CasesClosing - CasesCarried)`. This represents total movements for the day.
 `CasesNetChange    ` | `int              `  | The change in cases for the day: `CasesClosing - CasesOpening`. Positive counts represent more new cases identified than resolved; negative counts represent more cases being resolved than identified.