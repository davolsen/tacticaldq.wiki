The `Refresh` Procedure takes a Measure `<id>` (uniqueidentifier) or Measure `<code>`, selects all rows returned by the associated SQL View, and stores the results. The process is as follows:

1. Look up the details of the supplied `@MeasureID` or `@MeasureCode` in the `Measures` View. Specifically the name of the *measure view*
2. `SELECT *` from the *measure view* into a temporary table
2. Merges the temporary table into the [`Cases` table](Cases-Table).
    - New Cases are added
    - Cases in the [`Cases` table](Cases-Table) but not the *measure view* are deleted.
> :information_source:
>
> The `Cases` Table is a Temporal (System-Versioned) table. A full history is retained. See details in the [`Cases` table](Cases-Table) page.

# `RefreshFromQueue` Procedure

This procedure is executed automatically by the [`RefreshesPending` Service Broker Queue](Refresh-Schedule#RefreshesPending-Service-Broker-Queue) when a refresh task is added by the [`Schedule` procedure](Schedule-Procedure) (technically, the procedure is *Activated* when a *Message* is *Sent* on a *Conversation* using the [`Scheduler` Service Broker Service](Refresh-Schedule#Scheduler-Service-Broker-Service))

The only work the `RefreshFromQueue` procedure does is to *Receive* the next message on the [`RefreshesPending` Service Broker Queue](Refresh-Schedule#RefreshesPending-Service-Broker-Queue), extract the `MeasureID` from the XML message and execute the `Refresh` procedure with the `MeasureID`.