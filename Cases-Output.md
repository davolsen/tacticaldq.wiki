Tactical DQ's core functions are focused on maintaining lists and statistics on data quality issues. For these data quality issues to be resolved, lists must be created and distributed to people who can take actions to resolve them. TDQ itself does not have a mechanism to create formatted *Case Lists* or distribute them. The expectation is that as part of TDQ's implementation, an external system will interface with TDQ to obtain the information required, and handle file creation and distribution.

TDQ does include a set of obtains to support an external case file management system:

* [`OutputCaseLists` view](#OutputCaseLists-View): The *Case Lists* for each *Measure*, tracking the *Current*, *New* and *Old* lists.
* [`OutputCaseListPublish` procedure](#OutputCaseListPublish-Procedure): Returns the current *Case List* for a *Measure* and records it as *Published*
* [`OutputCaseListUnpublish` procedure](#OutputCaselistUnpublish-Procedure): records a case list as *Unpublished*

The expected process followed by the external case file management system is as follows:

1. Get the *List of Case Lists* from the [`OutputCaseLists` view](#OutputCaseLists-view)
2. For each *Case List* identified as `'NEW'`:
   1. Execute the [`OutputCaseListPublish` procedure](#OutputCaseListPublish-Procedure) with the `MeasureID`. This will mark the *Case List* as `Published`, meaning that in future queries to the [`OutputCaseLists` view](#OutputCaseLists-view) it will be marked as `'CUR'`, or as `'OLD'` if it has been superseded
   2. Construct a file using the XML output
   3. Either use the provided `CaseListName` or store a mapping of the `RefreshID` to the file location in the external case file management system
3. For each *Case List* identified as `'OLD'`:
   1. Remove the case list from distribution by using either the `CaseListName`, or looking up the `RefreshID` in the file location mapping maintained by the external case file management system
   2. Execute the [`OutputCaseListUnpublish` procedure](#OutputCaselistUnpublish-Procedure) with the `RefreshID`. This will mark the *Case List* as `Unpublished`, removing it from the [`OutputCaseLists` view](#OutputCaseLists-view)
	
The following diagram depicts the components and processes above:

![Diagram: https://github.com/davolsen/tacticaldq-diagrams/blob/main/Case%20List%20Features.png?raw=true](https://github.com/davolsen/tacticaldq-diagrams/blob/main/Case%20List%20Features.png?raw=true "Case List Features")

## `OutputCaseLists` View

Returns a list of *Case Lists*. There is a row for each current Case List, or for which an action is expected.

| Column           | Type              | Usage and Interpretation
|------------------|-------------------|-------------------------
|`MeasureID`       |`uniqueidentifier` |The unique identifier for the *Measure*, relates to the [`Measure` view](Measure-View).
|`MeasureCode`     |`nvarchar(100)`    |The human-consumable unique code for the *Measure*
|`RefreshID`       |`int`              |The *Refresh* that resulted in changes to the *Cases*, requiring a new *Case List*. Relates to the [`Refreshes` table](Refreshes-Table)
|`TimestampStarted`|`datetimeoffset(0)`|The date and time the *Refresh* started.
|`Published`       |`bit` default 0    |When `1`, indicates that the *Case List* has been extracted and distributed. This by the [`OutputCaseListPublish` procedure](#OutputCaseListPublish-Procedure)
|`Unpublished`     |`bit` default 0    |When `1`, indicates the *Case List* has been removed from distribution. This is set by the [`OutputCaseListUnpublish` procedure](#OutputCaselistUnpublish-Procedure)
|`CaseListStatus`  |`varchar(3)`       |Either `'NEW'`, `'CUR'` or `'OLD'`. See [below](#Case-List-Status) for details.
|`CaseListName`    |`nvarchar(260)`    |An automatically generated filename: `{Measure Code} {Measure Definition} {TimestampStarted}`. The `{Measure Definition}` part is truncated to fit. `{TimestampStarted}` is formatted as `YYYY-MM-DD HHmm`

### Case List Status

The `CaseListStatus` field returned from the `OutputCaseLists` view communicates the recency of the case list and the action that should be taken.

Status | Interpretation | Action
-------|---------|-------
`'NEW'`| The case list contains changes to the cases and had not yet been published.<br><br>A case list has this status if there has been a change to the number of cases since the most recently published case list, or no case lists for this measure have been published.<br><br>There will be no more than one case list for each Measure with this status.|Call `OutputCaseListPublish` with the `MeasureID` to retrieve the case list XML.<br><br>Restructure the XML data in a human-readable format and publish it.<br><br>Either use the provided `CaseListName` or store the `MeasureID`.
`'CUR'`|This is the current case list. There have been no changes since this list.<br><br>A case list has this status if it has been published and there have been no changes since.<br><br>There will be no more than one case list for each Measure with this status.|None
`'OLD'`|This case list was previously published but has been superseded.<br><br>|Remove the case list from distribution, then call `OutputCaseListUnpublish` with the `RefreshID`

Additional notes:

1. If there are any current cases for a Measure, there will always be at least one case list with the `CaseListStatus` of `'NEW'` or `'CUR'`, but not both.
2. There can be zero or many case lists with the `CaseListStatus` of `'OLD'`
2. If there are no current cases for a measure but previously published case lists, there will be no case lists with the the `CaseListStatus` of the `CaseListStatus` of `'NEW'` or `'CUR'` and at least one with the status `'OLD'`
3. If there are no current cases for a measure and all previous case lists have been unpublished, there will be no rows for that measure.

## `OutputCaseListPublish` Procedure

The `OutputCaseListPublish` procedure returns the most current case list. The output is a single row with the following columns:

| Column     | Type| Usage and Interpretation
|------------|-----|-------------------------
|`RefreshID` |`int`|The *Refresh* that resulted in changes to the *Cases*, requiring a new *Case List*. Relates to the [`Refreshes` table](Refreshes-Table)
|`MeasureXML` |`xml`|An XML object with *Measure* details, following the format of [`ReportMeasuresActivityXML` view](Measures-View#ReportMeasuresActivityXML-View)
|`ReportXML` |`xml`|An XML object the *Case List*, from the [`ReportCasesXML` view](Cases-Table#ReportCasesXML-View)