This section details the main concepts of Tactical DQ.

### Measure

In TDQ *Measures* are sets of rules written in SQL that search for specific data quality issues. A *Measure* should be thought of as the **definition** of data quality issues. For example "Customers with an invalid address" or "Stock received than a month ago not invoiced" are definitions of data quality issues. The SQL statement should be thought of as the *mechanism* used to find *Cases* that meet the definition of the measure.

In TDQ, *Measures* are maintained as [SQL Views](https://docs.microsoft.com/en-us/sql/relational-databases/views/views?view=sql-server-ver15), referred to as [**Measure views**](Measure-Views), with embedded XML metadata that describe them. The [`Measures` view](Measures-View) and related objects provide information about *Measures* present in the database.

A [*Measure views*](Measure-Views) returns a *Case List* upon *Refresh*.

### Refresh

The task of finding the current *Cases* of a *Measure* and recording them is called a *Refresh* of that *Measure*, or *Refreshing* the *Measure*. *Refreshes* occur automatically according to the [*Refresh Policy*](Measure-Views#Refresh-Policy-and-Time-Offset) of the *Measure*.

In TDQ the [`Refresh` procedure](Refresh-Procedure] performs this task.

### Case

A *Case* is a specific instance of a data quality issue defined by a *Measure*. Typically this is a specific record with a specific field that had a data quality issue, in a specific table. However, in some cases it does not make sense to consider a data quality issue to be so specific, for example:

* A customer must have a mobile phone **or** work phone number. A missing mobile phone number on its own is not the specific issue, so no one specific field is the problem.
* Duplicate customer names. It is not one of the duplicates that is the specific issue.
* Unshipped sales orders on closed customer accounts. Either the sales order should be reversed, or the customer account re-opened; neither alone are the specific issue

This also means that it is misleading to add up *Cases* counts over multiple *Measures*, and compare this to record counts. For example, (*Case* Count/Record Count) cannot be considered a "defect rate". A *Measure* may cover multiple objects, and a *Case* multiple records.

In TDQ cases are stored in the [`Cases` table](Cases-Table). There are various supporting views to examine current and historical cases.

### Case List

A *Case List* is a set of *Cases*, for a specific *Measure*, at a point in time. *Case Lists* are used to locate *Cases* and resolve them. They are time sensitive because changes to the data will change the 

### Schedule

The *Refresh* of *Measures* is a reoccurring event, according to the *Measure*'s [metadata](Measure-Views#Refresh-Policy-and-Time-Offset). The frequency of the *Schedule* depends on factors, including the [configuration](Configuration) of the [SQL Agent job](Scheduler-Agent-Job) and the refresh policy and time offset for each specific *Measure*.

For details see [Refresh Schedule](Refresh-Schedule)