This section details the main concepts of the Tactical DQ.

### Measure

In TDQ *Measures* are sets of rules written in SQL that search for specific data quality issues. A *Measure* should be thought of as the **definition** of a specific data quality issues. For example "Customers with an invalid address" or "Stock received than a month ago not invoiced." are definitions of data quality issues. The SQL statement should be thought of as the *mechanism* used to find and count records that meet the definition of the measure.

In TDQ measures are created as SQL Views, referred to as [**Measure views**](Measure-Views), with embedded XML metadata that describe them. The [`Measure` view](Measure-View) and related objects provide information about *Measures* present in the database.

### Case

A *Case* is a specific instance of a data quality issue identified by a *Measure*. Typically this is a record in a specific table, However, in some cases it does not make sense to consider a data quality issue to be a specific record, because it is the disagreement between two records that constitutes the issue. This is why the word *Case* is used. Furthermore, a specific record may be the subject of multiple *Measures*, and so will be represented by multiple *Cases*. It would be misleading to count cases as records in such a situation.

In TDQ cases are stored in the [`Cases` table](Cases-Table). There are various supporting views to examine current and historical cases.

### Refresh

The task of collecting all *Cases* from a *Measure* is called a *Refresh* of that measure.

### Schedule

The *Refresh* of *Measures* is a reoccurring event, according to the *Measure*'s [metadata](Measure-Views#Refresh-Policy-and-Time-Offset). The frequency of the *Schedule* depends on factors, including the [configuration](Configuration) of the [SQL Agent job](Schedule-Agent) and the refresh policy and time offset for each specific *Measure*.

In TDQ there is a main operational loop in which:

1. A reoccurring [SQL Agent job](Schedule-Agent) checks triggers the [`Schedule` procedure](Schedule-Procedure)
2. The [`Schedule` procedure](Schedule-Procedure) looks for *Measures* due for *Refresh* and queues a *Refresh* task on the [`RefreshesPending` queue](Schedule-Procedure)
3. The *Refresh* itself occurs, performed by the [`Refresh` procedure](Refresh-Procedure). A history of *Refresh* events is stored in the [`Refreshes` table](Refreshes-Table). This updates the [`Cases` table](Cases-Table).