*Case Lists* are the specific results from a [*Measure View*](MeasureViews). The Case List features provide a method of managing cases list files.

1. The `OutputCaseLists` keeps track of which case lists are current, which are new and should be output, and which are old and should be deleted.
2. The `OutputCaseListsPublish` procedure returns a case list and records that it has been published
3. The `OutputCaseListsUnpublish` procedure records a case list as removed

### `OutputCaseLists` view

Returns a list of *Case Lists*.

### Case List Status

The `CaseLisStatus` field returned from the `OutputCaseLists` view communicates the recency of the case list and the action that should be taken.

Status | Meaning | Action
-------|---------|-------
`'NEW'`|The case list contains changes to the cases and had not yet been published|Call `OutputCaseListPublish` with the `MeasureID` to retrieve the case list and publish it
`'CUR'`|This is the current case list. There have been no changes since this list.|None
`'OLD'`|This case list was previously published but has been superseded|Remove the case list from distribution, then call `OutputCaseListUnpublish` with the `RefreshID`

