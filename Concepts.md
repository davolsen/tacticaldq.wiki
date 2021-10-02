This section details the main concepts of the Tactical DQ.

### Measure

In TDQ *Measures* are sets of rules written in SQL that search for specific data quality issues. A *Measure* should be thought of as the **definition** of a specific data quality issues. For example "Customers with an invalid address" or "Stock received than a month ago not invoiced." are definitions of data quality issues. The SQL statement should be thought of as the *mechanism* used to find and count records that meet the definition of the measure.

In TDQ measures are created as SQL Views, referred to as [**Measure views**](Measure-Views), with embedded XML metadata that describe them. The [`Measure` view](Measure-View) and related objects provide information about *Measures* present in the database.

A [*Measure views*](Measure-Views) returns a *Case List* upon *Refresh*.

### Refresh

The task of collecting all *Cases* from a *Measure* is called a *Refresh* of that measure, or *Refreshing* the *Measure*.

### Case

A *Case* is a specific instance of a data quality issue identified by a *Measure*. Typically this is a specific field of a specific record in a specific table. However, in some cases it does not make sense to consider a data quality issue to be so specific, for example:

* When the data quality issue is related to multiple fields. or example, it may be required for a customer to have a mobile phone or work phone number. A missing mobile phone number on its own is not the specific issue.
* When the data quality issue is multiple records in the same table. For example, duplicate customer names. It is not one of the duplicates that is the specific issue.
* When the data quality issue is a conflict disagreement between two records in two separate tables. For example, unshipped sales orders on closed customer accounts. Either the sales order should be reversed, or the customer account re-opened; neither alone are the specific issue

This also means that it is misleading to sum a count of *Cases* over multiple *Measures*, and compare this to record counts. For example, (*Case* Count/Record Count) cannot be considered a "defect rate". A *Measure* may cover multiple objects, and a *Case* multiple records.

In TDQ cases are stored in the [`Cases` table](Cases-Table). There are various supporting views to examine current and historical cases.

### Case List

A *Case List* is a set of *Cases*, for a specific *Measure*, at a point in time. *Case Lists* are used to locate *Cases* and resolve them. They are time sensitive because changes to the data will change the 

### Schedule

The *Refresh* of *Measures* is a reoccurring event, according to the *Measure*'s [metadata](Measure-Views#Refresh-Policy-and-Time-Offset). The frequency of the *Schedule* depends on factors, including the [configuration](Configuration) of the [SQL Agent job](Scheduler-Agent-Job) and the refresh policy and time offset for each specific *Measure*.

In TDQ there is a main operational loop in which:

1. A reoccurring [SQL Agent job](Scheduler-Agent-Job) checks triggers the [`Schedule` procedure](Schedule-Procedure)
2. The [`Schedule` procedure](Schedule-Procedure) looks for *Measures* due for *Refresh* and queues a *Refresh* task on the [`RefreshesPending` queue](Schedule-Procedure)
3. The *Refresh* itself occurs, performed by the [`Refresh` procedure](Refresh-Procedure). A history of *Refresh* events is stored in the [`Refreshes` table](Refreshes-Table). This updates the [`Cases` table](Cases-Table).