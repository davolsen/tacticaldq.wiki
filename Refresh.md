# Refresh Procedure

The `Refresh` Procedure takes a Measure `<id>` (uniqueidentifier) or Measure `<code>`, selects all rows returned by the associated SQL View, and stores the results. The process is as follows:

1. Look up the details of the supplied `@MeasureID` or `@MeasureCode` in the `Measures` View. Specifically the name of the *measure view*
2. `SELECT *` from the *measure view* into a temporary table
2. Merges the temporary table into the [`Cases` table](Cases).
    - New Cases are added
    - Cases in the [`Cases` table](Cases) but not the *measure view* are deleted.
> :information_source:
>
> The `Cases` Table is a Temporal (System-Versioned) table. A full history is retained. See details in the [`Cases` table](Cases) page.