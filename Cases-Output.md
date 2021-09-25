The *Case List* features of TDQ provide a method to help with managing the distribution cases list files. TDQ itself does not have a mechanism to create formatted case lists or distribute them. These methods are intended to support the implementation of an automation framework to do this.

1. The `OutputCaseLists` keeps track of which case lists are current, which are new and should be output, and which are old and should be deleted.
2. The `OutputCaseListsPublish` procedure returns a case list and records that it has been published
3. The `OutputCaseListsUnpublish` procedure records a case list as removed

![Diagram: https://github.com/davolsen/tacticaldq-diagrams/blob/d0e8529905f92707957543e83144aca77f1a9bd3/Case%20List%20Features.png](https://github.com/davolsen/tacticaldq-diagrams/blob/d0e8529905f92707957543e83144aca77f1a9bd3/Case%20List%20Features.png "Case List Features")

### `OutputCaseLists` view

Returns a list of *Case Lists*. There is a row for each action that should be taken for each Measure.

### Case List Status

The `CaseListStatus` field returned from the `OutputCaseLists` view communicates the recency of the case list and the action that should be taken.

Status | Interpretation | Action
-------|---------|-------
`'NEW'`| The case list contains changes to the cases and had not yet been published.<br><br>A case list has this status if there has been a change to the number of cases since the most recently published case list, or no case lists for this measure have been published.<br><br>There will be no more than one case list for each Measure with this status.|Call `OutputCaseListPublish` with the `MeasureID` to retrieve the case list and publish it
`'CUR'`|This is the current case list. There have been no changes since this list.<br><br>A case list has this status if it has been published and there have been no changes since.<br><br>There will be no more than one case list for each Measure with this status.|None
`'OLD'`|This case list was previously published but has been superseded.<br><br>|Remove the case list from distribution, then call `OutputCaseListUnpublish` with the `RefreshID`

Additional notes:

1. If there are any current cases for a Measure, there will always be at least one case list with the `CaseListStatus` of `'NEW'` or `'CUR'`, but not both.
2. There can be zero or many case lists with the `CaseListStatus` of `'OLD'`
2. If there are no current cases for a measure but previously published case lists, there will be no case lists with the the `CaseListStatus` of the `CaseListStatus` of `'NEW'` or `'CUR'` and at least one with the status `'OLD'`
3. If there are no current cases for a measure and all previous case lists have been unpublished, there will be no rows for that measure.

## `OutputCaseListPublish` procedure

The `OutputCaseListPublish` procedure returns the most current case list, along with 