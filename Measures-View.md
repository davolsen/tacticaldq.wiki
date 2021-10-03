The `Measures` view provides information about [*Measure views*](Measure-Views). Measures views are SQL View objects that match the naming pattern:

	[{HomeSchema}].[{HomePrefix}{MeasurePattern}]
	
Where `{HomeSchema}`, `{HomePrefix}` and `{MeasureViewPattern}` are the [Config](Configuration) values in [`Box` table](Box-Table).

The `Measures` view [*Measure views*](Measure-Views), extracts their XML metdata, and returns column data:

## `Measures` view

The `Measures` view has the following output columns:

|Column              |Type              | Usage and Interpretation
|--------------------|------------------|-------------------------
|`ObjectName`        |`nvarchar(522)`   |The name of the SQL object in the format `[Schema].[Name]`
|`MeasureID`         |`uniqueidentifier` NULLable|The unique identifier from the `<ID>` metadata XML tag. If two views have the same `<ID>`, then this will be NULL for the second and subsequent views. This means MeasureID can be reliably treated as unique. Note that in such cases `Valid=0`.
|`Valid`             |`int`             |When `1`, the metadata is well formed and consistent. This is used in a number of places. For example the `MeasuresActivity` view, which is in turn is used by the [`Schedule` procedure](Schedule-Procedure), does not schedule any tasks for views with `Valid=0`. See details on what constitutes validity [below](Measure-Views#Validity).
|`MeasureCode`<br>`MeasureDefinition`<br>`MeasureOwner`<br>`MeasureCategory`     |`nvarchar(100)`<br>`nvarchar(500)`<br>`nvarchar(100)`<br>`nvarchar(100)`<br>All NULLable|Values extracted from the metadata XML tags of the same name<br><br>Note that `MeasureCode` could be duplicated, but this will also mean `Valid=0`
|`RefreshPolicy`     |`nvarchar(20)` NULLable|The `<RefreshPolicy>` metadata tag if present and valid. If the tag is missing, the `RefreshPolicyDefault` [Config](Configuration) value is used. If present but invalid, this is NULL
|`RefreshTimeOffset` |`time(0)` NULLable|The `<RefreshTimeOffset>` metadata tag converted to time if present and valid. If the tag is missing, the `RefreshTimeOffsetDefault` [Config](Configuration) value is used. If present but invalid, this is NULL
|`RefreshTimeMinutes`|`int`             |The `RefreshTimeOffset` converted to minutes. For example `01:15` will be `75` minutes.
|`RefreshWeekDay`    |`int`             |If the `RefreshTimeOffset` is one of `Mo`,`Tu`,`We`,`Th`,`Fr`,`Sa`,`Su`, this is a number from `1` to `7`representing the day of the week. This follows SQL Server's [DATEFIRST](https://docs.microsoft.com/en-us/sql/t-sql/statements/set-datefirst-transact-sql?view=sql-server-ver15) setting. 
|`ReportFields`      |`xml`             |The content of the `<ReportFields>` as an XML object
|`Errors`            |`varchar(4000)`   |When `Valid=0` this is a concatenated list of errors.

### Validity

A [*Measure view*](Measure-Views) is considered valid when is passes all the following rules:

1. There is a valid `<Measure></Measure>` XML object embedded in the view.
2. There is `<ID>` tag that is formatted as a [`uniqueidentifer` in string format](https://docs.microsoft.com/en-us/sql/t-sql/data-types/uniqueidentifier-transact-sql?view=sql-server-ver15).
3. The `<ID>` is unique. If two or more measures have the same `<ID>` then all will have `Valid=0` in the `Measures` view. The measure with the first `<Code>` (alphabetically sorted) will have the `MeasureID` column populated, while the rest will be `NULL`.
4. There is a `<Code>` tag.
5. The `<Code>` is unique. If two or more measures have the same `<Code>` then all will have `Valid=0` in the `Measures` view, but the `MeasureCode` column will still be populated.
6. If present, the `<RefreshPolicy>` and `<RefreshTimeOffset>` are valid. See [Add a Measure, Refresh Policy and Time Offset](Measure-Views#Refresh-Policy-and-Time-Offset) for details. These can be omitted, in which case defaults will be used.

# `ReportMeasuresActivityXML` View







