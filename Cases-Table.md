A row for each row returned by the measure view, the last time it was refreshed. Each case row is a set of properties and values which can be used to locate the record that failed the data quality conditions programmed into the measure view, in a system of record.

This table contains only *current* cases. The `CasesResolved` Table retains a full history. This is a **Temporal Table**, also known as *System-Versioned*. Any rows updated or deleted are automatically copied to the *History* table.

| Column | Type | Usage and Interpretation
|--------|------|----
| `CaseID` | `int` Primary Key identity | Automatically generated unique sequence number for the *case*.
| `MeasureID` | `uniqueidentifier` | Reference to the *measure* to which this *case* related. Joins to the `Measures` View
| `RefreshID` | `int` | Reference the [`Refreshes` table](Refreshes-Table) row, from which the `TimestampStarted` and `TimestampCompleted` columns can be retrieved
| `CaseValue1` ... `CaseValue9` | `nvarchar(4000)` nullable | The values returned by measure view. The column names are stored in the [`Refreshes.CaseColumns` table column](Refreshes-Table).
| `CaseValuesExtended` | `nvarchar(4000)` nullable | A concatenation of columns and column values beyond the 9th, or as much will fit in 4000 characters. Takes format `Name10=Value10;Name11=Value11...`
| `CaseChecksum` | `int` | The checksum value of the row from the measure view[^1].
| `Identified` | `datetime2(0)` | The *UTC* date and time when the record was created. This is automatically set, and is part of the temporal table definition
| `Resolved` | `datetime2(0)` | Part of the temporal table definition, gets automatically and permanently set to `9999-12-31 23:59:59`. This does not have a meaningful interpretation in the `Cases` Table, other than the simple meaning that the case is still current. There is a matching column in the `CasesResolved` which is set when a case is updated or deleted. 

[^1] Uses the SQL function `BINARY_CHECKSUM()` :information_source: Row checksum is from the measure view, **not** the `Cases` Table. Running `BINARY_CHECKSUM()` on the `Cases` Table will probably not get the same result due to type conversion and the `CasePropertiesExtended` column for views with 10+ columns.

# `CasesResolved` Table

The `CasesResolved` table has the same schema as the `Cases` table, except that the `Resolve` column will be set to the *UTC* date and time when it was deleted. For details, see the [`Refresh` procedure](Refresh-Procedure]

# `ReportCases` View

# `ReportCasesXML` View

# `ReportCasesDaily` View

# `ReportCasesDailyXML` View